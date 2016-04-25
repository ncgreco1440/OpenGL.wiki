#Gameconfig Namespace

The Gameconfig Namespace is your globalized control panel for all variables you want to make global throughout the duration of your OpenGL Application. I've placed extern variables here for the application window's _TITLE_, _HEIGHT_, and _WIDTH_. You may add more extern variables here if you wish remember that to use them, you must prefix them with **gconf::**  

You'll also notice that globalized functions also appear here. Right now you'll find two callback function prototypes that correspond to key and mouse input. As of 04/25/16 only direct key and mouse button presses/releases will trigger a callback, you wish to utilize mouse movement (for camera rotations, etc...) then a quick trip to GLFW's documentation will set you on the right path. 

    #ifndef Gameconfig_h
    #define Gameconfig_h

    #include <GL/glew.h>
    #include <GL/glfw3.h>
    #include <iostream>

    namespace gconf
    {
    /**********************************************************!
    * VARBIABLES
    **********************************************************/
        extern const char * TITLE;
        extern const int HEIGHT;
        extern const int WIDTH;
    
    /**********************************************************!
    * FUNCTIONS
    **********************************************************/
        void key_callback(GLFWwindow* window, int key, int scancode, int action, int mode);
        void mouse_callback(GLFWwindow* window, int button, int action, int mods);
    };

    #endif