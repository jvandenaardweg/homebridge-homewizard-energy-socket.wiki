When you first start the Apple Home App after installing the Homebridge Plugin, you will be presented with the message that some Outlets are found. An Outlet is an accessory type that we assigned to it, to let HomeKit handle these Energy Sockets properly.

![example-found](https://user-images.githubusercontent.com/5155373/205513294-50b5401a-652a-4f94-8a66-0a8cb7ab5bb5.png)

When you Continue, you will have the ability to assign a name to this Energy Socket:

![example-edit-name](https://user-images.githubusercontent.com/5155373/205513699-a8255329-0c5c-4462-a3ec-281c6719ceb4.png)

But, how do you know which Energy Socket this is?

Because the Homebridge Plugin has no access to the names you assigned to the Energy Sockets, there are two ways to identify which Energy Socket it is:

1. The easiest way: use the "Identify" button. This will make the Energy Socket flash green a couple of times, so you know which one it is.

OR

2. The `3c39727ff1e` in the screenshot represents the ID of the Energy Socket. You can find this ID for each Energy Socket in the Energy app. 

Open the Energy app, go to your Settings and select an Energy Socket. Below the name of the Energy Socket is the ID:

![example-energy-socket-id](https://user-images.githubusercontent.com/5155373/205513678-ab43a57d-c156-4540-8548-16d42883c3cc.png)

As you can see in this example, this Energy Socket is connected to my Washing Machine (Wasmachine is Dutch for Washing Machine). So we can assign the name "Wasmachine" to this Energy Socket in the Apple Home App.

If you have lots of Energy Sockets, you can leave the names as is, and edit them afterwards. Each accessory in the Home app has their ID listed as a Serial Number. Long press on an Energy Socket in the Apple Home app and select "Accessory Details". Then, go to the settings page by tapping on the settings icon on the bottom right. This will open the screen in the screenshot below where Serial Number is the ID of the Energy Socket.

![example-accessory-id](https://user-images.githubusercontent.com/5155373/205513910-8f5cd312-5471-42e8-8633-8510f600b0ec.png)

