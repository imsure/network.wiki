* ISPs makes money via forwarding bit stream, it is like a bit pipe. Other AS like Google, Yahoo, they make money via the content they provide.
* Eyeball networks (Comcast, centurylink, etc) Vs. Content networks (Google, Yahoo, etc)
* small AS like UofA should at the bottom of AS hierarchy because it does not forward packets, it only generates traffic and used as a sink to traffic. 
* default routing: this happens between customer and ISP. If customer doesn't know where to forward packets, then just forward it to ISP. For peer to peer, this default routing policy is not good.
* Some peer links cannot be identified due to BGP policy.
* Even today's Internet is inter-connected with high redundancy, it does not mean we can reach to each other because the restriction of BGP policy. Today's Internet is not like what Paul Baran's paper envisioned which is an ideal network.
* Sometime, if fiber optic cable was cut off in the ocean, China and U.S may loose connection even there are other physical path exists. ISPs may have to make some special agreement to route the traffic.
* Illustration of how an peer to peer AS can play tricks to benefit itself.

![AS-trick-example](https://github.com/imsure/network/blob/master/supplement/AS-trick-example.png)