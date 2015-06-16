Welcome to the contactmanager-2.0 wiki!
使用总结：
其他的和源代码中的操作步骤一样，
就是在执行了node app.js 之后出现了问了:
KyleZhang-MacBook-Air:contactmanager-2.0 kylezhang$ node app.js 
connect.multipart() will be removed in connect 3.0
visit https://github.com/senchalabs/connect/wiki/Connect-3.0 for alternatives
connect.limit() will be removed in connect 3.0
Express server up and running for the API on port 3000 on IP 127.0.0.1
events.js:85
      throw er; // Unhandled 'error' event
            ^
Error: failed to connect to [localhost:27017]
    at null.<anonymous> (/Users/kylezhang/Documents/contactmanager-2.0/node_modules/mongoose/node_modules/mongodb/lib/mongodb/connection/server.js:555:74)
    at emit (events.js:118:17)
    at null.<anonymous> (/Users/kylezhang/Documents/contactmanager-2.0/node_modules/mongoose/node_modules/mongodb/lib/mongodb/connection/connection_pool.js:156:15)
    at emit (events.js:110:17)
    at Socket.<anonymous> (/Users/kylezhang/Documents/contactmanager-2.0/node_modules/mongoose/node_modules/mongodb/lib/mongodb/connection/connection.js:534:10)
    at Socket.emit (events.js:107:17)
    at net.js:459:14
    at process._tickCallback (node.js:355:11)

注意了：根据error的events.js：85提示是解决不了问题的
最后在提示上下文看了下，感觉应该是mongonDB的问题，试着手动把mongonDB启动，
然后再运行node app.js
OK，可以了；
