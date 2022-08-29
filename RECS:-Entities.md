As you might have noticed before, RECS uses something called Entity (or plural 'Entities') to manage components. Entities are simply integers or more namely std::uint32_t. They represent individual objects in the system. An entity can have as many components as you give it. 

Be careful when generating entities however! Creating too many entities will cause undefined behavior. Look out for the recs::DEFAULT_MAX_ENTITIES variable for the default set max amount of entities, alternatively you can set you own max amount by setting it as a parameter when creating the recs_registry.

When an Entity is created with the recs_registry, a copy of said entity will be returned through the function. This can be used later on to get specific components from said entity.