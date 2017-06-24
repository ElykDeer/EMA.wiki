# What can the Bin do?
The can do the following things:
 - Edit Containment:
   - Insert Entities To Track (```insert(Entity*)```)
   - Remove Entities          (```remove(Entity*)```)
   - Move Entities            (```move(Entity*, unsigned int newX, unsigned int newY)```)

 - Update Internals:
   - Call The Update Function For All Entities  (```updateEntities()```)
   - Call The Update Function For All Hexes     (```updateHexes()```)

 - Create Iterators:
   - All Entities In The Structure (```getAll()```)
   - All Entities Of A Given Type  (```getAllOfType<Type>()```)
   - All Entities Near A Given One (```getAllNear(Entitiy*, unsigned int distance)```)
   - All Entities Of A Given Type Near One (```getAllNear<Type>(Entitiy*, unsigned int distance)```)
   - All Hexes In The Structure    (```getAllHexes()```) (Alternatively, just get the 2D vector of Hex* ```getHexMap()```)
