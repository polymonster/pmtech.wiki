The entity component system (ecs) is a data-oriented structure of arrays system for updating and rendering entities. It stores all entity components in contiguous arrays of memory and processes components sequentially to provide predictable memory access and instruction uses so the compiler and cpu can work to achieve maximum theoretical throughput.

### Critical Path

Ecs is designed with the critical path in mind, which is frame by frame looping over and updating of large numbers of entities. Entity components are stored in linear memory arrays and indices are used to access to be as minimal and fast as possible. The entities array stores a mask of which components an entity contains, and the component array may looped over many times per frame to maintain good instruction cache performance. 

In the best case every entity having every component no loop would be wasted and the data and instruction cache misses would be minimal.

```c++
for (u32 n = 0; n < scene->num_entities; ++n)
{
    // controlled transform
    if (scene->entities[n] & CMP_TRANSFORM)
    {
        // .. generate local matrix from transform
    }
}
```

If we have the case where no entities had a component the cost of the loop is still minimal because we iterate over the entities array which is data cache friendly linear memory access. In the case of a large scene containing 65k entities the cost to loop and check all entity flags is 50us.

Performance could be increased by sorting the entities and having ranges of entities that can be skipped over, but this has not yet been considered because performance has been fine so far and such optimisations might be application specific.

The basic order of operations happening each frame built into ecs is as follows:

- Take a local transform (translation, quaternion rotation, scale) and generate a local matrix.
- Multiply entities local matrix by their parents world matrix to generate entity world matrix.
- Transform AABB extents define by min and max by world matrix to get world AABB per entity.
- Reverse update child to parent to grow parent extents to contain their children.
- Update cbuffer for per-entity draw call which contains world matrix, inverse world matrix and user specified data such as colour.
- Take all light entities and pack into light buffer.
- Take all lights with shadow maps and generate shadow matrices.

### Hierarchies

To keep memory linear and the hierarchy flat, children must be stored in an array index greater than their parents, this means when we do matrix multiplication for transformation hierarchies the parent world matrix would have been calculated before the child. The parent index of a child is stored in another array called parents.

```c++
for (u32 n = 0; n < scene->num_entities; ++n)
{
    // heirarchical scene transform
    u32 parent = scene->parents[n];
    if (parent == n)
        scene->world_matrices[n] = scene->local_matrices[n];
    else
        scene->world_matrices[n] = scene->world_matrices[parent] * scene->local_matrices[n];
}
```

### Advanced operations

Due to the nature of these constraints moving entities, parenting entities is a more complex operation both to write code and also performance wise. But this is ok because these kinds of operations should be once in a while operations and not happening all the time, so we are happy to pay the price when needed. The ecs api provides utility functions to help:

```c++
void swap_entities(ecs_scene* scene, u32 a, s32 b);
void clone_selection_hierarchical(ecs_scene* scene, u32** selection_list, const c8* suffix);
void instance_entity_range(ecs_scene* scene, u32 master_node, u32 num_nodes);
void bake_entities_to_vb(ecs_scene* scene, u32 parent, u32* node_list);
void set_entity_parent(ecs_scene* scene, u32 parent, u32 child);
void set_entity_parent_validate(ecs_scene* scene, u32& parent, u32& child);
```

To add new entities a number of different functions are provided, a free list is used to provide constant time obtaining of a new empty node.

```c++
u32  get_next_entity(ecs_scene* scene); // gets next entity index o(1)
u32  get_new_entity(ecs_scene* scene);  // allocates a new entity at the next index o(1)
void get_new_entities_contiguous(ecs_scene* scene, s32 num, s32& start, s32& end); // finds contiguous space o(n)
void get_new_entities_append(ecs_scene* scene, s32 num, s32& start, s32& end);     // appends them on the end o(1)
```

### Generic access to entity components

Due to the nature of some operations such as copying entity components, accessing them in a literal manner can become tiresome and a lot of work. All component arrays can also be accessed as a generic component array which stores the size of the type and a pointer to the array. This makes it easy to perform bulk operations such as undo and redo in the editor, saving and loading, copying entities and so on.

```c++
for (u32 i = 0; i < scene->num_components; ++i)
{
    generic_cmp_array& cmp = scene->get_component_array(i);
    memcpy(cmp[dst], cmp[src], cmp.size);
}
```

During such operations care must be taken because an entity component may contain references to other resources such as render buffers or physics resources, these things need may need to be fixed up manually but the common case for plain data is simple to just memcpy.


### Saving / Loading

As mentioned in the previous section we can perform bulk operations simply by memcpy to write data, the same happens during saving and loading. The entire entity scene is saved out into memory with only strings such as names having to be written out in a special way so they can be read back. When loading a scene rendering resources and physics resources must be recreated but all the required information to do so is stored in entity components during save.
