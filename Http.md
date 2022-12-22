### Http
1. It stands for Hyper Text Transfer Protocol.
2. As name says it is a protocol or rule that should be followed by any hyper text to get transferred across the web.
3. Created by Tim Berner Lee in 1991 who also created HTML and Web.

***


### Http 0.9
1. Telnet friendly protocol.
2. Before web browsers, Telnet was the medium to communicate so Http 0.9 was created which was client server protocol.
3. User request something, he/she gets something in response & connection closes.
4. This was the limitation of Http 0.9
5. Html docs were sent/ received through this protocol.

Request - GET /mypage.html

Response - 
`<html>`
  `A very simple HTML page`
`</html>`

***


### Http 1.0
1. Web browser was created by Tim Berner Lee, also HTML which was rapidly evolving.
2. Now transferring only html docs was not enough and we needed some protocol to transfer images, text documents or any document.
3. Response status introduced to verify if the connection is ok or something.
4. Images can be transferred as well as other documents.

Request - GET /mypage.html HTTP/1.0

User-Agent: NCSA_Mosaic/2.0 (Windows 3.1)

Response - 
200 OK
Date: Tue, 15 Nov 1994 08:12:31 GMT
Server: CERN/3.0 libwww/2.17
Content-Type: text/html

`<HTML>`
`A page with an image`
  `<IMG SRC="/myimage.gif">`
`</HTML>`

***
