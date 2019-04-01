The entity component system (ecs) is a data-oriented structure of arrays system for updating and rendering entities. It stores all entity components in contiguous arrays of memory and processes components sequentially to provide predictable memory access and instruction uses so the compiler and cpu can work to achieve maximum theoretical throughput.

It is designed with the common use case in mind, which is frame by frame updating of large numbers of entities. Entities are store in linear memory and indices are used to access components for minimal cost to access entity components. The entities array is looped over many times to maintain good instruction cache performance. In the best case every entity having every component no loop would be wasted and the data and instruction cache misses would be minimal.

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

If we have the case where no entities had a component the cost of the loop is still minimal because we iterate over the entities array which is linear memory. In the case of a large scene 65k entities the cost to loop and check an entity flag is 50us.

Performance could be increased by sorting the entities and having ranges of entities that can be skipped over, but this has not yet been considered because performance has been fine so far and such optimisations might be application specific.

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
