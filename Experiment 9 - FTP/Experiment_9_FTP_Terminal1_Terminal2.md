# Experiment 9 -- FTP (File Transfer Protocol)

## Aim

To install and configure an FTP server using `vsftpd` and perform file
and directory operations between an FTP client and server.

## What is FTP?

FTP (File Transfer Protocol) is a client-server protocol used to
transfer files between computers over a network.

-   **Server:** Stores files and provides FTP access.
-   **Client:** Connects to the server to upload or download files.
-   **Control connection:** Uses TCP port 21.
-   **Important:** Traditional FTP does not encrypt usernames, passwords
    or transferred data. Use it only in a controlled lab; use secure
    alternatives for sensitive data.

## Practical setup

For this demonstration, Terminal 1 and Terminal 2 can be two terminal
windows on the **same Ubuntu/Linux computer**. The client connects to
the local server using `127.0.0.1`.

------------------------------------------------------------------------

# Terminal 1 -- FTP Server

Run these commands in order.

## 1. Update package information and install vsftpd

``` bash
sudo apt update
sudo apt install vsftpd ftp
```

**Meaning:** Installs the FTP server (`vsftpd`) and command-line FTP
client (`ftp`).

## 2. Configure the FTP server

``` bash
sudo nano /etc/vsftpd.conf
```

Find these settings and make sure they are set as follows:

``` text
anonymous_enable=NO
local_enable=YES
write_enable=YES
```

**Meaning:** - `anonymous_enable=NO` -- Disables anonymous login. -
`local_enable=YES` -- Allows local Linux user accounts to log in. -
`write_enable=YES` -- Allows permitted write operations such as uploads
and file changes.

Save the file: press `Ctrl + O`, Enter, then `Ctrl + X`.

## 3. Restart the FTP service

``` bash
sudo systemctl restart vsftpd
```

**Meaning:** Restarts the FTP server so the configuration changes take
effect.

## 4. Check server status

``` bash
sudo systemctl status vsftpd
```

**Expected result:** Look for `active (running)`.

Press `q` to leave the status screen.

## 5. Create a test file in your Linux home directory

``` bash
echo "Hello, this is FTP practical" > ~/hello.txt
```

**Meaning:** Creates a file named `hello.txt` in the server user's home
directory.

Check that it exists:

``` bash
ls -l ~/hello.txt
cat ~/hello.txt
```

**Expected result:** The file listing shows `hello.txt`, and `cat`
displays its text.

------------------------------------------------------------------------

# Terminal 2 -- FTP Client

Open a second terminal window on the same computer.

## 1. Start the FTP client

``` bash
ftp
```

**Meaning:** Opens the FTP command prompt.

## 2. Connect to the local FTP server

At the `ftp>` prompt, type:

``` text
open 127.0.0.1
```

Log in using your normal Linux username and password.

**Expected result:** A successful login message, commonly
`230 Login successful`, followed by the `ftp>` prompt.

`127.0.0.1` means localhost (this same computer). If the server is on
another computer, use that server's IP address instead.

## 3. Download a file -- GET

At the `ftp>` prompt:

``` text
get hello.txt
```

**Meaning:** Downloads `hello.txt` from the server to the client's
current local directory.

**Typical successful result:** A transfer-complete message, commonly
code `226`.

## 4. Create a local file for uploading

First leave the FTP prompt:

``` text
bye
```

Back in the normal Terminal 2 shell, create a file:

``` bash
echo "This is an uploaded test file" > upload.txt
```

**Meaning:** Creates `upload.txt` on the client computer, ready to
upload.

Reconnect:

``` bash
ftp
```

At the FTP prompt:

``` text
open 127.0.0.1
```

Log in again with your Linux username and password.

## 5. Upload a file -- PUT

At the `ftp>` prompt:

``` text
put upload.txt
```

**Meaning:** Uploads the local `upload.txt` file from the client to the
server user's home directory.

**Typical successful result:** A transfer-complete message, commonly
code `226`.

## 6. Create a directory -- MKDIR

``` text
mkdir hello
```

**Meaning:** Creates a directory named `hello` in the remote server's
current working directory.

**Typical result:** A directory-created response, commonly code `257`.

## 7. Delete a remote file -- DELETE

``` text
delete upload.txt
```

**Meaning:** Deletes `upload.txt` from the remote server. Only do this
with the test file created for this practical.

**Typical result:** A successful delete response, commonly code `250`.

## 8. Remove a remote directory -- RMDIR

``` text
rmdir hello
```

**Meaning:** Removes the remote directory `hello`. It must be empty.

**Typical result:** A successful remove-directory response, commonly
code `250`.

## 9. Disconnect and exit

``` text
disconnect
bye
```

**Meaning:** - `disconnect` -- Closes the current FTP connection. -
`bye` -- Exits the FTP client.

------------------------------------------------------------------------

# Important FTP commands -- Quick revision

  Command              Purpose
  -------------------- ------------------------------------------
  `open`               Connects to the FTP server
  `get filename`       Downloads a file from server to client
  `put filename`       Uploads a file from client to server
  `delete filename`    Deletes a file on the server
  `mkdir foldername`   Creates a directory on the server
  `rmdir foldername`   Removes an empty directory on the server
  `disconnect`         Closes the current FTP connection
  `bye`                Exits the FTP client

## Understanding the common FTP response codes

  Code    Meaning
  ------- ----------------------------------------------
  `220`   FTP server is ready
  `331`   Username accepted; password is required
  `230`   User logged in successfully
  `150`   Server is opening a data connection
  `226`   File transfer completed successfully
  `250`   Requested file or directory action completed
  `257`   Directory created or its name returned

Exact response text can differ between FTP server versions.

## AI use-case example -- AI-Based Irrigation Advisory

An irrigation system can collect soil-moisture and temperature readings
and send the dataset to an AI server for analysis. The FTP `put`
operation can upload a test dataset from a client to the server, while
`get` can download a generated irrigation advisory report from the
server to the client.

FTP only transfers the files; the AI model performs the actual analysis
and generates the recommendation.

## Conclusion

In this experiment, we installed and configured the `vsftpd` FTP server
and used an FTP client to establish communication with the server. We
configured the server to allow local-user login, disabled anonymous
access, and enabled permitted write operations. We then created a test
file on the server and connected to it from a second terminal using the
`open` command. We performed file downloading using `get`, file
uploading using `put`, remote file deletion using `delete`, directory
creation using `mkdir`, and directory removal using `rmdir`. Finally, we
used `disconnect` and `bye` to close the connection and exit the FTP
client.

Through this practical, we understood the FTP client-server architecture
and how files and directories can be managed between two computers over
a network. We also learned that traditional FTP uses a separate control
connection and data connection, and that its credentials and data are
not encrypted. FTP can be used in a controlled lab to demonstrate file
exchange, such as transferring sensor datasets to an AI server and
downloading generated irrigation advisory reports.

## Troubleshooting notes

-   If `ftp: command not found` appears, install the client with
    `sudo apt install ftp`.
-   If the server does not start, check `sudo systemctl status vsftpd`.
-   If login fails, verify the Linux username/password and that
    `local_enable=YES` is set.
-   If upload fails, verify `write_enable=YES` and the user's directory
    permissions.
-   If a file is not found, check that it exists in the relevant local
    or remote working directory.
-   Use only test files and an FTP server/network you are authorized to
    access.
