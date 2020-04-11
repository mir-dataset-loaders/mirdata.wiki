# Core Principles
1. **Ease of Use**: `mirdata` should be easy to use.
2. **Ease of Contribution**: It should be as easy and lightweight as possible to contribute to `mirdata`.
3. **Clarity of Code**: `mirdata`'s code should be easy to read.
4. **Flexibility**: `mirdata`'s code should favor flexibility over generalizability.
5. **Beginner Friendly**: If any of the above principles do not hold for Python beginners, we have failed!
6. **Reliability**: `mirdata` should be well-tested and work reliably.
7. **Eficiency**: we should optimize the time of contributors.

## P1: Ease of Use
* The API should, whenever possible, avoid exposing classes to the user.
* "It should be easy to do basic things", such as downloading and loading a dataset.
* The documentation should be complete and clear, and include examples.
* We do not use kwargs

#### Example: Why is `Track` a class and not a dictionary?
We would like `Track` objects to simply be dictionaries and not classes. However, since the data provided in `Track` objects give you access to in-memory annotation and audio data, this can quickly take up lots of space if it was a dictionary. In a class, we're able to use properties and cached-properties in order to lazy load data as it's used, which we cannot do easily in a dictionary.

## P2: Ease of Contribution
* Adding a new dataset loader should be well documented and easy, especially for someone unfamiliar with the library
* `mirdata` code should be easy to read
* The tests should be written in a way that's easy to read, at the cost of verbosity.

## P3: Clarity of Code
* Whenever possible, we use simple data types like dictionaries and arrays instead of classes.
* We avoid kwargs and pointers
* We prefer readability at the cost of redundancy / verbosity

## P4: Flexibility
The data provided in music datasets vary widely in format and conventions. `mirdata` should not force dataset structure or annotations into "one-size-fits-all" standards. We work with datasets as-is and aim to provide their data as-is, without forcing it into a particular format. Enforcing standards often either over-simplifies data or overcomplicates it's structure.
* dataset modules may be flexible in the functions & annotations they provide
* Track objects may have any attributes or properties that make sense for the dataset, and it need not conform to a specific standard
* We require a minimal amount of consistency across dataset modules and Track objects
    * dataset modules require a `download`, `load`, `validate`, `cite` and `track_ids` method, and we believe these to be universal to all datasets.
    * Track objects require a `to_jams()` method.

#### Example: audio loaders
Audio loaders might require to load audio that is mono or multi-channel depending on the dataset. For this reason, we let each dataset loader specify how to load audio freely.

#### Example: Jams support
If users require a standardized format across all datasets, we support conversion to `jams` format via the `Track.to_jams()` method. 

## P5: Beginner-Friendly
* `mirdata` should be easy for beginners to use.
* It should be easy for beginners to contribute.
* Beginners should be able to read and understand the majority of the code.

## P6: Reliability
* The code should be thoroughly tested.
* We should prioritize fixing bugs over adding new features
* We should be responsive to issues and contributions

## P7: Efficiency
All `mirdata` contributors are investing their valuable time to make the library better. To be respectful with their time, we should be as efficient as possible in reviewing and addressing issues. This includes: 
* Assign issues and reviews evenly to split efforts.
* Work only on issues and reviews when requested, to avoid doubling efforts.
