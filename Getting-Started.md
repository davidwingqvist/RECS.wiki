The entire RECS is based on the recs::recs_registry which is located in the recs_base.h header file.

The 'recs_registry' is basically a storage container that can store different structs (otherwise called components) in a data-oriented manner.

As a small example, here's how to create a component and add it to a new entity.

``{

``recs::recs_registry base;

``auto Entity = base.CreateEntity();

``base.AddComponent<THESTRUCTUREHERE>(Entity);

``}

Here we first create the registry and generate a new entity, which afterwards we add a component to said entity.