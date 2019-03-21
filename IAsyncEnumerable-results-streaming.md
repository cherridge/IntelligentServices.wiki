Intelligent services will wrap controller methods returning IAsyncEnumerable into a streamed service, which sends to the client in chunks, gives status and progress and allows cancelling.


For example,
ListWords:

![image](https://user-images.githubusercontent.com/1172165/54758157-915d9700-4be3-11e9-8cfb-8aa4ff9d46fa.png)

Which may be a method that takes time on the server,
on the client we can use await foreach:

![image](https://user-images.githubusercontent.com/1172165/54758334-e4374e80-4be3-11e9-8dac-a8d25ad42b42.png)

The streaming results object contains the new items from that chunk and status/progress

![image](https://user-images.githubusercontent.com/1172165/54758449-1943a100-4be4-11e9-9db4-92bbce1cf4c8.png)
