```
cmake -D CMAKE_BUILD_TYPE=DEBUG -D CMAKE_INSTALL_PREFIX=/Users/twj/code/gporca/target-D GPOS_INCLUDE_DIR=/Users/twj/code/gporca/target/include -D GPOS_LIBRARY=/yournamedir/gporca_home/lib/libgpos.dylib -D XERCES_INCLUDE_DIR=/yournamedir/gp-xerces_home/include -D XERCES_LIBRARY=/yournamedir/gp-xerces_home/lib/libxerces-c.dylib ../
```


```
cmake -GNinja -D CMAKE_BUILD_TYPE=DEBUG -H. -Bbuild
ninja install -C build

rm -fr build/*
rm -rf /usr/local/lib/libgpdbcost.2.53.4.dylib 
rm -rf /usr/local/lib/libgpdbcost.dylib         
rm -rf /usr/local/lib/libgpopt.3.dylib          
rm -rf /usr/local/lib/libgpos.2.53.4.dylib      
rm -rf /usr/local/lib/libgpos.dylib
rm -rf /usr/local/lib/libgpdbcost.3.dylib       
rm -rf /usr/local/lib/libgpopt.2.53.4.dylib     
rm -rf /usr/local/lib/libgpopt.dylib            
rm -rf /usr/local/lib/libgpos.3.dylib


rm -rf /usr/local/include/naucrates
rm -rf /usr/local/include/gpdbcost
rm -rf /usr/local/include/gpopt
rm -rf /usr/local/include/gpos

```