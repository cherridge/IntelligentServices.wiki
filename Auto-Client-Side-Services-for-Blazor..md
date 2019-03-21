
Intelligent services will create blazor client side services ready to be injected, based off a common interface in a shared library, known by the client and implemented on the server.


For example, create an interface, then implement that interface on a controller

![image](https://user-images.githubusercontent.com/1172165/54756005-332eb500-4bdf-11e9-8f7b-3a67cd73e5f4.png)
![image](https://user-images.githubusercontent.com/1172165/54756086-62ddbd00-4bdf-11e9-8ee3-14b0c0e31e97.png)




Then client side all you need to do is request a service is created for that interface,
And then inject into your page as you need. Final version should have standardised error catches etc.

![image](https://user-images.githubusercontent.com/1172165/54756132-7be66e00-4bdf-11e9-8eba-9dec70efb70b.png)
![image](https://user-images.githubusercontent.com/1172165/54756202-a1737780-4bdf-11e9-815d-4f237b47edeb.png)

