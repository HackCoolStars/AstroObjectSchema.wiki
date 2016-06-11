Table for including all types of measurements included in the database. The measurement types could be photometry, spectral types, abundances, proper motions, parallaxes etc.

# Fields
- id: Internal object ID. 
- type: Measurement type, for example proper motion, photometry, etc. 
- value: The measurement value of your data.
- uncertainty: The absolute error associated with the measurement value.
- units: The unit of the measurement.
- adopted_flag: Flag to indicate whether a particular measurement was used in the event of multiple measurements.
- object: Object/target name.
- reference: Reference to the object.
- observation: Observations of the target.

# Comments
- The "type" identifier is set up in such a way that multiple input values can be accommodated in the event that there is more than one observation.  