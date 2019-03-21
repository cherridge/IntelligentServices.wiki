# What is intelligent services?

* Intelligent services will create client side services ready to be injected, based off a common interface in a shared library, known by the client and implemented on the server.

1. For example, create an interface:

![image](https://user-images.githubusercontent.com/1172165/54756005-332eb500-4bdf-11e9-8f7b-3a67cd73e5f4.png)


2. Implement interface on server side controller

![image](https://user-images.githubusercontent.com/1172165/54756086-62ddbd00-4bdf-11e9-8ee3-14b0c0e31e97.png)


3. Then client side all you need to do is...

![image](https://user-images.githubusercontent.com/1172165/54756132-7be66e00-4bdf-11e9-8eba-9dec70efb70b.png)

4. And then inject into your page

![image](https://user-images.githubusercontent.com/1172165/54756202-a1737780-4bdf-11e9-815d-4f237b47edeb.png)



* Intelligent services will wrap controller methods returning asyncenumerables into a streamed service, which sends to the client in chunks, gives status and progress and allows cancelling.
Download the source, start it up, navigate to Test Service 2 then hit start for a demo

