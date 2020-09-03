* Consists of three main components:
> 1. Downloader
> 2. Persistence manager
> 3. Configuration manager
* Each component is represented by an interface or an abstract class, to allow for flexibility in terms of implementation
* Currently, the choices of implementation for each component are:
> 1. Downloads are performed over a REST API
> 2. Persistence is based on a regular file and directory structure
> 3. Configuration is performed through one or more XML documents
* The program runs on a batch job at a specified frequency