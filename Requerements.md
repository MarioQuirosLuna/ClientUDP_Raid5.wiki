> ● Processos Disk Nodes: they are responsible for storing user files (bytes) and associated metadata (database). The storage space of the Disk Node is fixed and the same for all. These processes use the following parameters of
> setting:

> ○ IP / Port: For communication with the Controller Node.

> ○ Path: Path where the data will be saved.

> ● Disk Nodes represent a disk in the RAID structure and each one uses a Media Structure scheme that stores the following information:

> ○ Books. They are files that store text. You must define the types to use.

> ○ Metadata. It is the data associated with the files such as the name, creation date and owner.

> ● Controller Node: This component is in charge of managing the storage and reading of the books in the RAID. The specific functions are:

> o Distribute the fragments of the books and the metadata in the RAID. This implies that both the books and the metadata have to be segmented.

> o Calculate the parity of the blocks in the RAID to support fault tolerance, and use it to obtain the books even when some disk of the RAID is lost because it goes out of operation.

> o Controller Node indexes the book locations.

> o Get the books and metadata from the RAID.

> o This component maintains the registry and addresses of active nodes.

> o Controller information is stored in a database.

> The system is scalable and is capable of having n nodes. Communication between ControllerNode (server) and saSEARCH (client) must be done via compressed messages using the Huffman algorithm (find out about this algorithm). Communication between all elements is done using UDP sockets. saSEARCH is a client application that connects to Controller Node to find the books and metadata on the RAID. This application requires entering the words of the search argument and must return the list of books that match the words entered using

> as a basis the metadata. Additionally, according to the search result, it must show the list of books and display their content when any of these are selected.

> Displaying the contents of the files requires using parity to display the workbook, even if some of the RAID disks fail.

> It is important to indicate that they cannot use libraries or frameworks. Everything must be programmed by you.