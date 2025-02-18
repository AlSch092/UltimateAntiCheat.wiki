Since there's no way to target specific games (given the huge number that exist), this project uses a generalized approach to detect & prevent cheats. The goal of the project is to do as much as we can from usermode, given the limitations of this environment.

## _Why usermode? Why not use a driver?_

With this being an open source project, I felt as though having it run in usermode was the best decision for usability, ability to collaborate, and compatibility between different Windows builds. Usermode allows people to easily run the program without changing their machine's settings (to allow unsigned drivers), while providing the assurance that their machine won't be bricked. I also found it an interesting challenge to see how effective a system could be while not needing a driver.

Most criticisms of the project seem to be around aspects which are completely out of the project's scope and cannot be inherently solved within our execution environment, such as: "the project is fundamentally wrong because anti-cheat should be server-sided", or "anti-cheat should run in kernelmode". This type of thinking is often by those unaware that business requirements may exist which prevent a specific technical style from being implemented, or simply don't understand project scope. While a kernelmode version of this project does exist, there is almost no point in making it open source, because:  

a) Almost all GitHub users won't have a valid EV certificate, and thus a KM project cannot be used practically  
b) Security-related kernelmode projects being open source can lead to easy exploitation  
c) I don't want to assume any liability for someone else who signs and deploys a driver with my code and then has their user's machines potentially compromised if any exploit happens to exist.  
d) A percentage of those who view the project will not want to run it (and thus won't be interested in it), since there is a risk that comes with running drivers.    

While it's true that a combination of server-sided (game-specific) anti-cheat along with a client-side is often best, the server-side aspects are out of scope for this project, as there's obviously no way of knowing what game someone wants to use the project on.

## _Multi-threaded vs. single-threaded_ 

There are upsides and downsides to having a single-threaded design versus being multi-threaded. A single-threaded program can only be effective if a server is present to exchange heartbeats, since someone can suspend the lone thread to easily bypass the system if no server is present. In contrast, using multiple threads introduces a burden of needing to verify that each thread is properly running. In a production environment, the thread that performs heartbeats & networking would check all other threads for suspensions, since the heartbeat thread cannot be suspended for an extended period of time without being kicked by the server. For the sake of usability as an open source project, many users won't want to start up the server, and thus a multi-threaded approach feels reasonable. Certain aspects such as process creation monitoring is also best suited for a multi-threaded system.

## _Privacy and file system reading_

The project aims to not rely on any file system scanning, or use any methods which could possibly invade the privacy of its users. Instead, it uses byte-pattern scanning of processes which are already opened, or newly created during the anti-cheat's execution. Because this project doesn't focus on any particular game, it doesn't make sense to scan files on the end user's machine or keep a repository of known cheat programs. If this program were deployed to protect an actual live game, then this could easily change, since value would be added by being able to collect evidence (via a file on disc) of any suspected cheaters. This could be done through a storing & retrieving a list of known CRC32 values of cheat programs.


_...This wiki is a work in progress, check back later for more updates!_

