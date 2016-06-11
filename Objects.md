The primary table for all of the objects or targets, from which all of the other tables reference. 

# Fields
- id: Internal identification number, unique to this database.
- ra: Right ascension in decimal degrees. 
- dec: Declination in decimal degrees. See comments below. 
- name: The target identifier, typically referencing a specific mission, survey, or catalog such as: HIP, HD, BD, TYCHO, 2MASS, Kepler, etc.
- reference: Link to citation(s) of the target (see ObjectReferences and References).

# Comments
- The RA and Dec are given in decimal degrees because this format is the most for importing into plotting routines. 
- Note, the combination of the RA and Dec might be the ultimate identifier in the instance that naming schemes do not match up. As a result, we suggest including as many decimal points as possible for both keywords in order to ensure the most accurate matching. 
- The reference query goes to both the ObjectReferences and References tables in order to enable multiple queries. Namely, observations can be found based on name, instrument, datetime, etc. 