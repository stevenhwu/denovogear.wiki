### Run one ctest
- Eclipse -> External tools -> `${script_location}`
- Arguments: `${resource_name}`

`${script}`
```
#!/bin/bash
name=`echo $1 | sed s/\.[^\.]*$//`
ctest --output-on-failure -R ${name} 
```

## Compiling and linking to different version of Boost
- Download boost_VER from online.
- Create new folder ~/.local/boost_VER
- In the downloaded boost folder; run the commands

  $ `./bootstrap.sh --prefix=/home/steven/include/boost_VER --with-toolset=clang --with-libraries=program_options,filesystem,system,test`

  $ `./b2`

  $ `./b2 install`

    If building with g++ then denovogear will not compile with clang (and vice-versa). Use "--with-toolset=clang" option when running boostrap
    Can use bootstrap option "--with-libraraies=program_options,filesystem,system,test" to build only the needed libraries.

  If everything succeeded should see a lib and an include directory in /home/steven/include/boost_VER
- Three different ways to get cmake to see the boost libraries and headers

    Use `cmake -DBOOST_ROOT=/home/steven/include/boost_VER ..`
