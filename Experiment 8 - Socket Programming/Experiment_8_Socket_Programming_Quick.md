# Experiment 8 – Socket Programming (TCP and UDP)

## 1. Setup – Windows CMD

```cmd
mkdir SocketPractical
cd SocketPractical
```

Check Java:

```cmd
java -version
javac -version
```

If Java/Javac is not installed, install a JDK (Java Development Kit), then reopen CMD.

## 2. TCP Server

Create file:

```cmd
notepad TCPServer.java
```

Paste and save:

```java
import java.net.*;
import java.io.*;

public class TCPServer {
    public static void main(String[] args) throws Exception {
        ServerSocket ss = new ServerSocket(5000); // Start server
        System.out.println("Server waiting...");

        Socket s = ss.accept(); // Wait for client

        BufferedReader in = new BufferedReader(
            new InputStreamReader(s.getInputStream())); // Receive

        PrintWriter out = new PrintWriter(
            s.getOutputStream(), true); // Send

        String msg = in.readLine(); // Read client message
        System.out.println("Client: " + msg);

        out.println("Hello Client!"); // Reply

        s.close();
        ss.close();
    }
}
```

## 3. TCP Client

Create file:

```cmd
notepad TCPClient.java
```

Paste and save:

```java
import java.net.*;
import java.io.*;

public class TCPClient {
    public static void main(String[] args) throws Exception {
        Socket s = new Socket("127.0.0.1", 5000); // Connect to server

        PrintWriter out = new PrintWriter(
            s.getOutputStream(), true); // Send

        BufferedReader in = new BufferedReader(
            new InputStreamReader(s.getInputStream())); // Receive

        out.println("Hello Server!"); // Send message

        String reply = in.readLine(); // Read reply
        System.out.println("Server: " + reply);

        s.close();
    }
}
```

## 4. UDP Server

Create file:

```cmd
notepad UDPServer.java
```

Paste and save:

```java
import java.net.*;

public class UDPServer {
    public static void main(String[] args) throws Exception {
        DatagramSocket ds = new DatagramSocket(5001); // Start UDP server

        byte[] buffer = new byte[1024];
        DatagramPacket dp = new DatagramPacket(buffer, buffer.length);

        System.out.println("UDP Server waiting...");
        ds.receive(dp); // Receive packet

        String msg = new String(dp.getData(), 0, dp.getLength());
        System.out.println("Client: " + msg);

        String reply = "Hello Client!";
        byte[] data = reply.getBytes();

        DatagramPacket response = new DatagramPacket(
            data, data.length, dp.getAddress(), dp.getPort());

        ds.send(response); // Send reply
        ds.close();
    }
}
```

## 5. UDP Client

Create file:

```cmd
notepad UDPClient.java
```

Paste and save:

```java
import java.net.*;

public class UDPClient {
    public static void main(String[] args) throws Exception {
        DatagramSocket ds = new DatagramSocket(); // Create client socket

        String msg = "Hello Server!";
        byte[] data = msg.getBytes();

        InetAddress ip = InetAddress.getByName("127.0.0.1");

        DatagramPacket dp = new DatagramPacket(
            data, data.length, ip, 5001);

        ds.send(dp); // Send packet

        byte[] buffer = new byte[1024];
        DatagramPacket response = new DatagramPacket(buffer, buffer.length);

        ds.receive(response); // Receive reply

        String reply = new String(
            response.getData(), 0, response.getLength());

        System.out.println("Server: " + reply);
        ds.close();
    }
}
```

## 6. Compile and Run

Compile all four files:

```cmd
javac TCPServer.java TCPClient.java UDPServer.java UDPClient.java
```

### Run TCP

**CMD Window 1 – Server:**

```cmd
java TCPServer
```

**CMD Window 2 – Client:**

```cmd
java TCPClient
```

### Run UDP

Stop/close the TCP run, then:

**CMD Window 1 – Server:**

```cmd
java UDPServer
```

**CMD Window 2 – Client:**

```cmd
java UDPClient
```

