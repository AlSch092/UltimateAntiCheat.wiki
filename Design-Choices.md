Since there's no way to target specific games (given the millions that exist), this project uses a generalized approach to detect & prevent. The goal of the project is to do as much as we can from usermode, given the limitations of this environment. 

**Why usermode? Why not use a driver?**  

Most criticisms of the project seems to center around aspects which are out of the project's scope and cannot be inherently solved within our usermode execution environment, such as "anti-cheat should be server-sided", or "anti-cheat should run in kernelmode". This type of thinking is often unaware that business requirements may exist which prevent a specific technical style from being implemented, or simply don't understand project scope. While a kernelmode version of this project does exist, there is almost no point making it open source, since:  

a) 99.9% of GitHub users won't have a valid EV certificate, and thus a KM project cannot be used practically  
b) Security-related kernelmode projects being open source can lead to easy exploitation  
c) I don't want to assume any liability for someone else who signs and deploys a driver with my code and then has their user's machines potentially compromised if any exploit exists.  

While it's true that a combination of server-sided (game-specific) anti-cheat along with a client-side is often best, the server-side aspects are out of scope for this project, as there's obviously no way of knowing what game someone wants to use the project on.

**Multi-threaded vs. single-threaded**:  

There are upsides and downsides to having a single-threaded design versus being multi-threaded. A single-threaded program can only be effective if a server is present to exchange heartbeats, since someone can suspend the lone thread to easily bypass the system if no server is present. In contrast, using multiple threads introduces a burden of needing to verify that each thread is properly running. In a production environment, the thread that performs heartbeats & networking would check all other threads for suspensions, since the heartbeat thread cannot be suspended for an extended period of time without being kicked by the server. For the sake of usability as an open source project, many users won't want to start up the server, and thus a multi-threaded approach feels reasonable. Certain aspects such as process creation monitoring is also best suited for a multi-threaded system.


_...This wiki is a work in progress, check back later for more updates!_

