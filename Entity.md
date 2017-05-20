The Entity object is one of the defining characteristic of EMA, allowing for any object derived from this to be organized within the API and updated.

The definition of the entity class is simple:

    class Entity
    {
    public:
        //Simple Constructor
        Entity(const int x, const int y);

        virtual void update() = 0;

        //Deconstructor for derived classes
        virtual ~Entity();
    
    protected:
        // X/Y Locations
        int x;
        int y;
    };

Notice that update is pure virtual - this is because every tick, the game _will_ call every object's update function.. This is the only hook that object has in the world: if the object does not update, and nothing acts on it, nothing will ever happen to this object.

The object also has an X/Y location in the world.. You can change this all you want, however you'd like (notice that it is protected, not private).