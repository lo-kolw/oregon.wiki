# Welcome to the oregon wiki!

## Downaloading...
To download Oregon, we use npm, Node, and libraries.  
Use the command below:
```
npm install oregonserver
```

## Initializating.

initial password: OAH137
In this document, we will learn how to use Oregon—well, it's quite easy.  
To get started, we'll use the code example shown in the README.  

```
const oregon = require("oregonserver")

// Create and insert basic info
const server = new oregon.Server({
    type: "server", 
    name: "SERVER",
    img: "NONE",
    webhooks: [],
    port: 25565,
    clusterMode: false,
    proxy: {
        host: "0.0.0.0",
        enabled: false
    }
})

// Sec for listen To listen
```

If you ran this code, you noticed that nothing happened. We need to use the `listen` function to run the program.  
Just as Express and WebSocket require it, this program is no different.  
So, let's explain the code...

```
server.listen()
```

To use plugins and events, we will use other listeners.  

Events:
```
server.on('listen', sv => {
    console.log(`Server ${sv.name} active in: ${sv.port}`)
})
server.on('connection', client => {
    console.log("[+] " + client.name)
})
server.on('disconnect', client => {
    console.log("[-] " + client.name)
})
```
Plugins:
```
oregon.web.op(server)
oregon.web.listen(25564)
```

End here.
Happy code.
