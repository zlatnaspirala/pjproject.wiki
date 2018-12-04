
 # ABOUT RUNNING

 - fix for MAC OS : 

` ./configure --enable-shared --disable-static --enable-memalign-hack`

 - fix for MAC OS Address already in use : 

  Find:

`  [sudo] lsof -i :3000`
  
  Kill:

  `kill -9 <PID>`


 IMPORTANT : 
  TLS - not working in LAN domain based on IP address.

 !
  https://trac.pjsip.org/repos/wiki/TLS
