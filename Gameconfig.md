#Gameconfig Namespace

**Overview**  
The Gameconfig Namespace is your globalized control panel for all variables you want to make global throughout the duration of your OpenGL Application. I've placed extern variables here for the application window's _TITLE_, _HEIGHT_, and _WIDTH_. You may add more extern variables here if you wish remember that to use them, you must prefix them with **gconf::**  

You'll also notice that globalized functions also appear here. Right now you'll find two callback function prototypes that correspond to key and mouse input. As of 04/25/16 only direct key and mouse button presses/releases will trigger a callback, if you wish to utilize mouse movement (for camera rotations, etc...) then a quick trip to [GLFW's documentation](http://www.glfw.org/docs/latest/group__input.html#ga7dad39486f2c7591af7fb25134a2501d) will set you on the right path. 

---

**The Code**  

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

This file is implemented with **Gameconfig.cpp** located in **/src**.

    #include <Gameconfig.h>

    /**********************************************************!
     * VARIABLES
     **********************************************************/
    const char * gconf::TITLE = "Game Engine";
    const int gconf::HEIGHT = 480;
    const int gconf::WIDTH = HEIGHT * 1.78;

    /**********************************************************!
     * FUNCTIONS
     **********************************************************/
    void gconf::key_callback(GLFWwindow * window, int key, int scancode, int action, int mode)
    {
        if(key == GLFW_KEY_ESCAPE && action == GLFW_PRESS)          //exit application with 'esc' key
            glfwSetWindowShouldClose(window, GL_TRUE);
    }

    void gconf::mouse_callback(GLFWwindow *window, int button, int action, int mods)
    {
        if(button == GLFW_MOUSE_BUTTON_1 && action == GLFW_PRESS)
        {
            double x, y;
            glfwGetCursorPos(window, &x, &y);
            std::cout << "You pressed the mouse button at (" << x << ", " << y << ")" << "!" << std::endl;
        }
    }

Note that some rudimentary input has already been implemented for you. Such as pressing the **ESC** key will invoke glSetWindowShouldClose() resulting in the application being terminated by the user.  
The application also couts the position of your mouse upon left clicking. The beginnings of button functionality...

_NEXT_ [GLSLProgram Class](https://github.com/ncgreco1440/OpenGL/wiki/GLSLProgram)