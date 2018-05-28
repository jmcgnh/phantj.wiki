This repo contains a fork from sparkfun/phant. My original intentions were to experiment here with fixes needed for running phant on my own server.

As of December 2017, Sparkfun discontinued Phant and their data service, putting their repo into archive mode.

One of the changes I was interested in pursuing was updating Phant to work as an https: service. There were pieces of this already present in the original code, but modifications were required to use it.

I also created a patch to expose the database keys if they were lost. One wouldn't want to run this patch in production, but it would allow one to safely delete a stream that was no longer wanted but for which the delete key was not available.

As a future replacement, I'm mainly looking at Thingspeak with a bit of exploration of Thingsboard. In the interim, I am once again running the stock "phant" behind HAProxy (to provide https and redirect ports) on a Turnkey-Linux node.js server. The nodejs environment on this appliance is old enough that Phant can run successfully.
