### Reflection on Secure In-Vehicle Communication

This paper introduces various types of in-vehicle communication buses, explaining their purposes, characteristics, and applications. It also discusses the potential security risks associated with data transmission over these buses.

Reading about these security risks reminded me of some real-world examples. For instance, some used car dealers manipulate vehicle mileage before selling their cars to make them appear less used than they actually are.

I have also come across software that allows users to modify or unlock hidden vehicle features. One example is BMW's Laserlight technology. By default, the laser headlights are activated only under specific driving conditions. However, by modifying the vehicle's software settings, owners may gain more control over when these headlights are activated.

These examples made me realize how important it is to protect in-vehicle communication systems against unauthorized access and data manipulation, as such modifications could potentially affect both vehicle functionality and driving safety.

Finally, the paper introduces various encryption techniques and security measures designed to protect in-vehicle communication systems.

However, modern encryption algorithms, whether symmetric or asymmetric, still carry the risk of key leakage. In the age of AI, if a manufacturer's systems are compromised, the keys stored there could be exposed. Therefore, until new encryption algorithms emerge, I think we should also consider protecting the keys themselves.

On the vehicle side, one possibility is to improve the manufacturing of core components that store or handle keys. For example, some components could be designed to be replaceable but not repairable. This would make it harder for attackers to open, modify or extract secrets from these components, and therefore reduce the risk of the vehicle being compromised.

On the manufacturer side, data could be split into several segments and sent separately, then reassembled by the vehicle. For example, the three segments "grgdffsdfsdb", "dfgfsfsa" and "fdsfdsfsc" each end with a marker letter (b, a and c). The vehicle can use these letters to put the segments back in order (a, b, c) and obtain the complete data. Even if an attacker intercepts only some of the segments, or receives them out of order, it would be much harder to recover the complete data.
