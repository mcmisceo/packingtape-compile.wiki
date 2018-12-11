First Compile (checks for the manifest, if not found runs this):
 - assign packs each pack an int id that's initially assigned alphabetically
 - build packs
    - mpm: figures out which mc items are to be used in the whole packset, then for each mc item it will go by pack id then by alphabetical of the model(s) that pack used in that item assigning hashed outputs of the mpm id into the range of `-16777216 -> 16777216`. once it has figured this out internally it parses through the packs to replace the mpm items with their given models
       - Animations will iterate down the line from the first frame's assigned hash. if it intercepts interception point will be iterated down to make room
       - A Model that by a weird chance gets assigned to `0` will be moved to `16777218`.
       - In the event of an overflow, models without an animation are given a random spot & this is printed to log.
    - score-ns: parses init function of each pack to find all the scoreboard objectives, then uses [MetroHash](https://github.com/jandrewrogers/MetroHash) ([npm module](https://www.npmjs.com/package/metrohash)) to generate all the names for them. it takes these generated hashes & replaces throughout the packs, including objectives that are called between packs for interfaces. all scoreboard objectives not declared with the `$` will be avoided when hashing (if it's overlapped it will iterate till it does not intercept, just like any other interception
    - tag-ns: parses through all the packs and replaces `:` with `..` in tags (simple, ik, but figured it makes more sense and allows tags to be easily used to interface in-game)
    - lootmerge: parses through loot tables of all the packs and reads the LM interface keys to merge them (to be figured out system) 
 - build manifest (at `worldfolder/pt-manifest.json`)
    - base: list all installed packs
    - mpm: list all custom items with their accompanying assigned numbers within their `pack`s
    - score-ns: list all scoreboard objectives with their accompanying hashes within their `pack`s
 - json-clean: removes all json comments, changes any `.jsonc` -> `.json`,  removes `models` & any other packingtape configuration from the `datapack.json`

Following Compile(s) (if the manifest *is* found and there is a new pack(s)):
 - Assigns new packs int id's alphabetically after the highest id in manifest
 - Continues rest as usual just for new packs
    - Exceptions:
       - Any interceptions of the previous manifest are moved around (randomized till not intercepting previous, if intercepting current packset additions, will shift) themselves until they find a spot, in order to not disturb the previous packset's in-game content, if a spot is not found it will error, not update, and put a new entry in the datapack.json to rebuild if they wish to update that pack.
       - lootmerge build is redone (when applicable)

In-Dev:
 - Scoreboards objective names are compiled to "name~~space~~:twelvewordso~~nly~~" (first 4 letters of the namespace are taken & name is cut off at 12 characters. Any conflicts are resolved with adding a number to the end of the namespace or name, at the cost of another character in the name)