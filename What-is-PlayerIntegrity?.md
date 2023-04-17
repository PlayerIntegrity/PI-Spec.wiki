# What is PlayerIntegrity?
PlayerIntegrity (PI for short) is an API server and spec for verifying and approving data exported and imported for use with a network's database.

An example for this would be a user's DDR scores exported from one server, imported to another.

### The problem.
Importing a player's data via JSON can be spooky sometimes, as users are able to edit data and import it without the end-server even knowing.
Most networks just use a simple honor system, and will just ban anyone who doesn't seem to be truthfully importing scores.

This works for most cases, but in large-scale situations, this can get quite hectic.

### The solution.
Some networks usually just won't allow exporting and importing of a user's data, but that tends to be problematic after a network goes down or a user decides to move to another network.

Other networks will decide to encrypt a user's data export, but that only allows networks that are connected to each-other or have a mutual connection, where they can share a decryption key. The issue here is that you now have a private key floating around, and could probably be obtained by someone with minimal effort.

Well, if both of those aren't perfect, what's left?
This is where **PI** comes in.

My goal is to streamline the exporting and importing user data by storing file hashes, associating them with a special ID, and then associating that export with a network. Importing would then be the opposite, where you send the ID and the hash of the file, and the server can respond if it's in the database or not, and if the origin is in a trusted server list.