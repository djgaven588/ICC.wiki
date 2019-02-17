Want to make your own custom client? You have come to the right place. Here you will find what you need to do to make a client that works with all servers. Let's get started!

First, you will need to be able to create a TCP connection in order to make a client. Almost any programming language will have the ability to do so, so pick whichever one supports it that you are comfortable with.

Now that you have picked your programming language, here is what happens, and how you need to handle it.
It is highly recommended that all data is treated as UTF8 text, as this is what servers send data as.

1. Connecting - The first thing your client should do, is connect to the server.
2. Wait for a response - You will need to now wait for a response from the server regarding the password status.
3. Password Status - The server will send you a message which will tell you if you need to send a blank message, or a password. If the response has a length greater than 0 (or is "passwordProtected"), you will need to send a message containing the password. Otherwise, you will need to send a message that is empty ("").
4. Password Valid - You will only get this if the server has a password enabled. If the message is "V", your password was valid, and you can continue. Otherwise, the message is from the server and will contain some information. You can try again.
5. Nickname - After you get passed password related things, you will be requested to send a nickname. The server will send you a message prompting you to do this after your password is validated which can contain some information. You will need to supply a nickname according to the servers rules which will be provided in the nickname request.
6. Nickname Valid - After sending a nickname, it will be checked by the server for specific conditions, and if valid, will be set and will send you a message. If the message is "V", your nickname was accepted. Otherwise, you will receive information regarding why it may be invalid. You can try again.
7. Connection Established - Your client is now connected, and will now receive messages that other clients are sending.

That is it! In the future, additional features may be added which will require your client to be updated. These will include the following:
-Encryption: Servers may require your connection be encrypted, and will specify this with the password. Encrypted servers will send a public RSA key if the second character after "passwordProtected" is a R, and you will be required to send a public key back for the server to encrypt an AES key which will be used in all further communication. This may change in the future, so check back here often.
-Images / Files: Images and files will be up to the clients to support. It should be sent as a link to ensure compatibility with all clients and servers. You can automate this process in your client.