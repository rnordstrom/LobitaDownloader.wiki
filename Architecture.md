# General
* Consists of three main components:
> 1. Downloader
> 2. Persistence manager
> 3. Configuration manager
* Each component is represented by an interface or an abstract class, to allow for flexibility in terms of implementation
* Exceptions and other relevant events are documented in a daily log file. Log history stretches back 30 days.
# Images
* The choices of implementation for each component are:
> 1. Downloads are performed over a REST API
> 2. Persistence is based on a regular file and directory structure
> 3. Configuration is performed through one or more XML documents
* The program runs on Windows Scheduler every hour
* To prevent excessive memory and network usage, the program downloads no more than 20 images at one time
# Video
* The choices of implementation for each component are:
> 1. Downloads are performed through HTML scraping
> 2. Persistence is based on a regular file and directory structure
> 3. Configuration is performed through one or more XML documents
* The program runs on Windows Scheduler every fifteen minutes
* To prevent excessive memory and network usage, the program downloads no more than 5 videos at one time