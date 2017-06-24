# What can the Bin do?
The can do the following things:
 - Edit Containment:
   - Insert Entities To Track (```insert(Entity*)```)
   - Remove Entities          (```remove(Entity*)```)

 - Update Internals:
   - Call The Update Function For All Entities  (```updateEntities()```)
   - Call The Update Function For All Hexes     (```updateHexes()```)

 - Create Iterators:
   - Get An Iterator For All Entities In The Structure (```getAll()```)
   - Get An Iterator For All Entities Of A Given Type  (```getAllOfType<Type>()```)
   - Get An Iterator For All Entities Near A Given One (```getAllNear(Entitiy*, unsigned int distance)```)
   - Get An Iterator For All Entities Of A Given Type Near A Given One (```getAllNear<Type>(Entitiy*, unsigned int distance)```)
   - Get An Iterator For All Hexes In The Structure    (```getAllHexes()```) (Alternatively, just get the 2D vector of Hex* ```getHexMap()```)
