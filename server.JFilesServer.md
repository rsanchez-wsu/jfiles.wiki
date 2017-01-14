The main class of the JFiles server application.

Package: [[server|server-package]]

Configs:

* `maxThreads` - Default 10
* `Port` - Default 9786

Currently supported commands:

* `list`
* `find <filename>`
* `findr <filename>`

### Constructors

#### + JFilesServer(int port)

Parameters:

* `port` - The port number for the server to run on.

### Member Variables

Private:

* `static int PORT` - Default value of 9786.
* `JFilesServerThread[] clients` - Default size of 50.
* `ServerSocket server`
* `Thread thread`
* `int clientCount` - The total number of clients connected.

### Functions

#### + static void main(String[] args)

Creates a new JFilesServer on member variable `PORT`.

#### + synchronized void handle(int id, String input)

Handles an incoming message from a client. The `id` is the id of the client, which comes from [[JFilesServerThread|server.jfilesserverthread]].getid(). `input` is the message from the client.

#### + synchronized void remove(int id)

Removes and terminates a client. The `id` is the id of the client, which comes from [[JFilesServerThread|server.jfilesserverthread]].getid().

#### + void run()

While true, wait for a client to connect. When a new connection is established, addThread() is called.

#### + void start()

#### + void stop()

#### + boolean isValid(String[] command)

Checks to make sure `command` has at least one argument.

#### + static String sendPath()

Returns the system.getProperties("user.dir").

#### - void addThread(Socket socket)

Initiates a new client thread and starts it.

#### - void setup() throws IOException

Accesses the XML configuration files and loads in the default configurations if there are any.

#### - void createXml() throws TransformerFactoryConfigurationError, TransformerException

Creates an XML file for something.

#### - static Node createNode(Document doc, String name)

Creates an XML node.

Parameters:

* `doc` - Document to create node for
* `name` - Name of node that should be created.

Returns the newly created Node element.

#### - int findClient(int id)

Searches through the clients array for the [[JFilesServerThread|server.jfilesserverthread]].getid() value that equals `id`. Returns the index value of the clients array.

#### - void findCmd(String dir, int id, String searchTerm)

Sends the list the files in the `dir` directory, filtered with `searchTerm`, to clients[`id`]. The search term can contain [[Glob Patterns|Glob-Pattern-Search]].

#### - void recursiveFindCmd(String dir, int id, String searchTerm)

calls findCmd() inside of all directories inside the `dir` directory.

### Related

* [[Search-Function]]
* [[Glob-Pattern-Search]]
* [[Command-Structure-Expansion-Ideas]]