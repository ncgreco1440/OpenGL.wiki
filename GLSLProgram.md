#GLSLProgram Class

The GLSLProgram Class is a bit heavier than the previous files so lets go through it step by step. It is worth mentioning now that I will not provide the implementation source code here as it won't contribute much to my actual explanation here, but rather just make this page much longer than it needs to be. However, you can always pull it up in your project.  

**Overview**  
The idea behind this class is to create shader program objects that can be switched in and out of our application as they need to be throughout the duration of our application. Shaders are essentially the blood of your graphical program. Without them, you don't have much room for design nor to flex your mathematical muscles. So with that, it would be very nice to simply invoked 1 or 2 functions to get our newest shaders up and running with this class taking care of all the compiling, linking, and error checking for us no?  

---  

**The Code**

    #ifndef glslprogram_h
    #define glslprogram_h

    #include <GL/glew.h>
    #include <string>
    #include <fstream>
    #include <iostream>

    class GLSLProgram
    {
    public:
        enum ShaderType
        {
            VERTEX,
            FRAGMENT,
            TESSILATION,
            GEOMETRY,
            PROGRAM
        };
        GLSLProgram():_programID(0), _vertexID(0), _fragmentID(0){};
        ~GLSLProgram();
    
        void compileShaders(const std::string& vertex, const std::string& fragment);
        void linkShaders();
        GLuint getUniformLocation(const std::string& uniformName);
        void use();
        void unuse();
    private:
        GLuint _programID;
        GLuint _vertexID;
        GLuint _fragmentID;
    
        std::string readShaderFile(const std::string& file);
        void compileShader(const std::string& filepath, GLuint id, ShaderType type);
        void checkCompileErrors(GLuint, ShaderType);
        void printShaderType(ShaderType);
    };

    #endif

The first thing to take note of is the class scoped enum **ShaderType**. This enum makes things a bit nicer, and comprehensible to look at later on when we need to specify what shader types we wish to make. PROGRAM is an enum for an actual shader program which is subject to all the error checking that regular shaders go through. 
 
    enum ShaderType
    {
        VERTEX,
        FRAGMENT,
        TESSILATION,
        GEOMETRY,
        PROGRAM
    };

Our constructor will use member initialization to set the GLuint (pointers) private data members to 0. For simplicity I only include a single vertex and a single fragment shader, but you can most certainly expand this to include a tessilation, geometry, and multiples of vertex/fragment shaders. 

    GLSLProgram():_programID(0), _vertexID(0), _fragmentID(0){};  

The next method in the public interface is compileShaders. This method will accept two const std::string & arguments which correspond to the vertex and fragment shader file paths. This function will internally invoke the class private methods to compile and attach the shaders to a new shader program. 

    void compileShaders(const std::string& vertex, const std::string& fragment);

linkShaders is the final initializing method you must invoke to actually complete the linking and compiling of the final shader program. This may be going away in a future build and will be baked into the compileShaders method. After linkShaders has been invoked successfully, we are ready to use and unuse our shader program.  

    void linkShaders();

In order for the shader to actually be of _use_ it needs to be _used_ before drawing takes place. However, we may not always want x shader to be in use when drawing all of our objects, sometimes we want shader x for sprite a and then we want to use shader w for sprite h...etc...So we need both a use and unuse method that will set our shader program be used by our GPU and then not be used by our GPU.  
 
    void use();         // invoked before drawing takes place
    void unuse();       // invoked after drawing takes place

Diving into one of the final beginner topics of shaders, we have a getUniformLocation method. This method will return a GLuint (pointer) to a uniform variable we set within our shader program. Getting access to this uniform variable allows us to assign it different values per draw call, which allows animation to happen. 

    GLuint getUniformLocation(const std::string& uniformName);