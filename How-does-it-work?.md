**PI** aims to be a decentralized API spec for end-users wanting to integrate it into their services.
As such, **PI** requires multiple parts to function.

# PlayerIntegrity-Central: The headmaster
PlayerIntegrity-Central (or PI-C for short) is the dedicated headmaster API server and database that is the main verification server.

**PI-C** is used as a verified "catalog" server of sorts.
While using **PI-C** is not required, it is **highly** recommended that a network enforces it whilst importing data.

Here's a quick and simple workflow getting started with **PI-C**.
* A user registers a network with **PI-C** on the webui, providing the following information:
  * Network name
  * API callback URL
  * Head network administrator's email address (uses account email if not specified)
* **PI-C** will generate and store a UUID with that network, and returns it to the user
* The user will generate an API key for accessing the API secured functions
* The user can then invite other admins to the network

The **PI** team can then "verify" the network, should they be inclined to do so. **PI** team can also ban a network. This is important later.

After all of that, you have a network in **PI-C** with the following information:
* Network's name
* Network administrators
* Admin's email
* Network's UUID
* Network's API auth key

"Now, what can you do with this?"
That brings us to the next part of **PI**...

# PlayerIntegrity-Trust: The main server
PlayerIntegrity-Trust (or PI-T for short) is the API server that a network will spin up for verification and authentication of data.

**PI-T** is able to be ran by *any* network, provided they follow the spec correctly. A basic **PI-T** server will soon be available, but not currently at the moment. The server will follow a pretty simple workflow, and will only have to pull data from **PI-C** for verifying the network's status.

Here's a general workflow of how **PI-T** should be used with exports.
* Player decides to export their profile
* Network sends the player data as a JSON object following whatever layout they see fit for the data to their **PI-T** server.
* **PI-T** will generate a UUID for the data
* The UUID is then stored into the database
* **PI-T** will generate a JSON element with the following data and pair it with the supplied data:
  * Current timestamp
  * File UUID
  * Network's UUID (can be `null`)
  * Network's callback URL
* The newly formed data is then hashed, with the hash being stored in the **PI-T** database
* Data is returned to the network, and then the player

So, that's exporting. What about importing the data?

Here's a general workflow of how **PI-T** should be used with imports.
* Player submits file to destination network
* Network parses file, pulls the source network UUID and callback URL
* If the network wants to verify the source server, you can use **PI-C** following this workflow:
  * Network sends **PI-C** the source network UUID
  * **PI-C** responds with the network's status and the stored callback URL
  * For added verification, you can check that the callback URLs match
  * The network can then choose to proceed depending on status
    * Status would be one of the following: `not_verified`, `verified`, `banned`
* After verification, the network will then contact the source **PI-T** server at the callback URL with the entire JSON file
* The source server will then pull the file UUID and compare the stored hash with the data
* Depending on the response from the source **PI-C** server, the network will then parse the data

And that's the complete breakdown of PlayerIntegrity!
