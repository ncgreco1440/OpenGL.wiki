#Main()

**Overview**

Like all C++ applications, we begin with a main function. The main function in this particular OpenGL  application does not have command line arguments as you aren't exactly meant to ever pass in arguments to begin  with, but who knows maybe a neat Easter Egg you'll want to add in command line arguments for those that are tech savvy. I have purposefully omitted them as they aren't necessary for what we are trying to do.  

---

**The Code**  

    #include <MainGame.h>
    #include <iostream>

    int main() {
        MainGame mainGame;
        mainGame.run();
        return 0;
    }

You'll notice that main is quite empty and that's exactly how we'd like it to be. The usefulness of this application is that you'll be up and running with OpenGL in no time, and when you want to make edits you simply adjust several lines of code most likely within MainGame and not in main() like so many abysmal tutorials do.  

**NOTES**

    #include <iostream> 

isn't necessary right now, and may be removed without penalty.  

__Next__ [Gameconfig Namespace](https://github.com/ncgreco1440/OpenGL/wiki/Gameconfig)