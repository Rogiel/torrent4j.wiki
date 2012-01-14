Starting torrent transfers with Torrent4J is easy. All you need to do is set up a few objects and you are done!
# The `TorrentController`
The torrent controller is responsible for, as the name suggests, controlling all torrent transfers. There can be several torrent controllers serving several other torrents. They need, however, to listen for peers at different ports.

## Creating a new `TorrentController`
While creating a new TorrentController you can choose which `TorrentProtocol` and which `TorrentStorage` you desire to use. At the moment, there is only a single `TorrentProtocol` but several `TorrentStorage` implementations. This guide will follow customization at a general point of view. For more detailed information, the sources should be consulted.

You can easily and rapidly create a new `TorrentController` using the default no-arg constructor, which will automatically use `PeerWireTorrentProtocol` and `NIOTorrentStorage` as default protocol and storage. The `NIOTorrentStorage` stores the torrent files directly into the working directory.

`final TorrentController controller = new TorrentController();`

If any of the default behavior is not intented, you can use other constructors to customize it's behavior, see as follow:

`final TorrentController controller = new TorrentController(new InMemoryTorrentStorage());` -> will create an new controller with default `TorrentProtocol` and `InMemoryTorrentStorage`

`final TorrentController controller = new TorrentController(new MyOwnTorrentProtocol());` -> will create an new controller with default `TorrentStorage` and an custom `MyOwnTorrentProtocol`

## Starting the controller
Now that the controller is instantiated, it must be started in order to begin download and serving other peer's requests. Starting a controller is done using the `TorrentController.start(int)` method. The single argument in the method defines the port in which the controller should listen for incoming connections. Example:

`controller.start(4578);` -> starts the controller and listen for incoming connections at port number `4578`.

# Loading the `.torrent` file
Once started the TorrentController, it's time to load the `.torrent` meta data file into memory. Doing so, is really easy with the static `Torrent.load()` methods. Those methods, provide an utility to parse and process torrent files and appends an default strategy to the transfer. See below how to load an torrent from an remote URL:

`final Torrent torrent = Torrent.load(new URL("http://releases.ubuntu.com/11.10/ubuntu-11.10-desktop-amd64.iso.torrent"));` -> this will load the torrent from an URL and parse it into an `Torrent` object

`final Torrent torrent = Torrent.load(Path.get("anyTorrentFile.torrent"));` -> this will load the torrent from an NIO.2 Path

# Registering the torrent to the controller
A single TorrentController can handle as many torrents as the hardware can support. To do so, you need to attach the torrent to the controller. A single torrent can only be attached to a single controller at a time (you can always load **another** instance of `Torrent` with the same file and start it with another controller!). The snippet below, registers the torrent into the controller, from that point onwards, the transfer is stared and everything is managed by the library. `TorrentStrategy` implementations can customize the transfer behavior as you desire, if you want to implement your own strategy, you need to inform the desired strategy at torrent loading time.

`controller.registerTorrent(torrent);` -> now, the torrent is registered into the controller and the transfer starts automatically

# The whole code
	final TorrentController controller = new TorrentController();
	controller.start(4578);
	final Torrent torrent = Torrent.load(new URL(("http://releases.ubuntu.com/11.10/ubuntu-11.10-desktop-amd64.iso.torrent"));
	controller.registerTorrent(torrent);