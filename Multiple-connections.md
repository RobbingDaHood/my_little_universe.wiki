To keep the software simple and keep it simple to use standard command line tools then the game will keep taking command line inputs. 

It does add some complexity when it comes to multiple processes accessing the games standard in, as stated in my question here: https://stackoverflow.com/questions/71448168/how-to-implement-a-command-line-interface-server 

# Named pipes
But it seems to be possible with named pipes: https://www.linuxjournal.com/content/using-named-pipes-fifos-bash 

They seem to exist for all OS
http://hints.macworld.com/article.php?story=20041025103920992 
https://versprite.com/blog/security-research/microsoft-windows-pipes-intro/ 

# TCP 
Alternatively is to listen for TCP on an open port. 

That would also make it easier for others to network the solution. 

It is also much easier to setup. 

Raw TCP is simple: https://askubuntu.com/questions/443227/sending-a-simple-tcp-message-using-netcat 