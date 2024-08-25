The [RakNet](http://www.jenkinssoftware.com/raknet/manual/introduction.html) is a protocol that was not developed by Mojang, but Mojang uses it in the bedrock edition from the very beginning, how long will it be part of bedrock edition? Hard to say, Mojang is developing a new protocol model in the background called [NetherNet](https://github.com/df-mc/nethernet-spec).

RakNet protocol is base on [**U**ser **D**atagram **P**rotocol (**UDP**)](https://en.wikipedia.org/wiki/User_Datagram_Protocol), UDP is a network protocol that offers amazing speed, but on the other hand, it is very unstable and data loss can be frequent, and this is where RakNet comes in and saves the day. Raknet has to solve the problem both with the order of sent packets and also to prevent their loss.

## RakNet Layers