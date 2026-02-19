Hey i am preparing for an interview and if the guy asked about this projects, the stacks, the workings some functions i used, the apis how i connected it, i need answers for it.

backend
framework - node with express.js v5 version 24.13.1 
database - MongoDB 
Auth - jsonwebtoken and bycrypt.js
weather and map APIs - openstreetmap API and weather API
file storage - cloudinary
elavation - openelavation API

Frontend
Framework - react-native via expo
navigation - expo-router
HTTP client - axios
secure storage - expo-secure-store
Encryption - tweetNacl

Authentication works - when the user logs in, it creates a jwt secret key, which expires every 15 days. this will stored in the expo-secure-store and fetches the user from mongoDB. Passwords are hashed by bycrypt.js using salt rounds of 10 meaning it will perform 2^10 iterations to hash the passwords

Trek recording works in a way that with the help of expo-location, it fetches the accurate location every 1 second and uses the pedometer in our phone to sense the movements. It calculates the 2 meters using haversine formula from the last marked location. the lat and long are stored as GeoJson Format and stored as linestring in mongoDB.

The chat is encrypted using E2EE using Tweetnacl. It creates a Nacl keypair. A Private and public key pairs are generated and stored in mongoDB user model 

sender fetches recipient's `publicKey` from the User model
Uses `tweetnacl` box encryption: `nacl.box(message, nonce, recipientPublicKey, senderPrivateKey)`
1. Recipient fetches messages
2. Decrypts using their private key and sender's public key
stored in cloudinary as base64 format- coverts  binary data (like images or executable files) into a printable ASCII string format.
It breaks data into 6-bit chunks and maps them to a 64-character set.

your API client work on the frontend using axios- it makes unsynchronous http requests. Asynchronous HTTP requests are a non-blocking** method of communication where a client sends a request to a server and then immediately continues to execute other tasks without waiting for the response.
- **Polyline** component draws the recorded trail path in real time (Strava orange `#fc4c02`)
- **Marker** components show waypoints with custom icons and colors
  
Offline scenarios accepts a bulk array of trek objects. The idea is that the frontend can record treks offline and sync them all at once when connectivity is restored

|                     |                                                    |                                                    |
| ------------------- | -------------------------------------------------- | -------------------------------------------------- |
| Node.js             | Same JS everywhere, non-blocking I/O               | Django = Python context switch; Spring = verbose   |
| MongoDB             | Native geo indexing, nested documents              | SQL = needs PostGIS + multiple tables for GPS data |
| React Native + Expo | One codebase, JS ecosystem, ready-made device APIs | Flutter = Dart; Native = two codebases             |
| JWT                 | Stateless, works on mobile without cookies         | Sessions = need server-side state                  |
| OpenStreetMap       | Free, better trail data in wilderness              | Google Maps = paid per request                     |
| TweetNaCl           | Expert-designed, no crypto decisions needed        | Custom AES = dangerous to implement yourself       |
| Cloudinary          | Free tier, simple SDK, CDN built-in                | S3 = overkill setup for this scale                 |
| bcryptjs            | Slow by design, built-in salting                   | SHA/MD5 = too fast, no salt                        |


GYMBRO
react 18 - it has many components based.
Vite - usually we use create react app, which is not suitable for large projects as it is slow
redux - It is used to  managing application state in a predictable, centralized, and immutable way.
zustand - even for redux the broilerplate is huge so we use zustand

there is no database, we just store data in the local storage with help of zustand store.

there is like a attendance type of chart. also a interface where we can add the exercises and reps and the completed status. also has a timer and music option which connects with the local songs that are in the phone. we have a body fat calculator 1.20*bmi + .23 *age -16.2. 

i have also used a openfoodfacts API for auto calculations of foods

PRSNL