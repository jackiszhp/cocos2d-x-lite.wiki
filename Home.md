
Welcome to the cocos2d-x-lite wiki!

Design docs are indeed needed, so people can understand the whole project better.

And this can act as a forum, so people can write down their understandings to help others to understand the architecture of this project.

One goal of this fork is to add a resumable pause of the game loop.
at present, I am testing it on iOS platform.

In CCApplication-ios.mm, I add

    void Application: pause(){
       if(_delegate){
        [(MainLoop *)_delegate stopMainLoop];
        [(CCEAGLView *)_view releaseCtx]; //I think it is safe to release the context here 
       }
    }

    void Application::resume(){
       if(_delegate){
          CCEAGLView *eaglview=()_view;
          [eaglview setupGLContext];
          eaglview.cbOnLayoutDone=^{
             [(MainLoop *)_delegate startMainLoop];
          };
          [eaglview setNeedsLayout]; //CCEAGLView.layoutSubviews will rebind the frame buffer
       }
    }

but it does not work. I do not know how does gfx utilizes opengl es.


multiple EAGLContex with a shared group vs. 1 EAGLContext with multiple destination frame buffer?

I check the code, for iOS, the only place to init context is in [CCEAGLView setupGLContext], so seems to be 1 EAGLContext with multiple destination frame buffers.


glFramebufferTexture2D appears in

     jsb_opengl_manual.cpp
         static bool JSB_glFramebufferTexture2D(se::State& s)
         static bool JSB_glFlushCommand(se::State& s)
     CCRednderTexture.cpp. 
         void RenderTexture::initFramebuffer()
            here the FrameBuffer allocated in CCEAGLView(_mainFBO) and allocated locally are associated? 
     DeviceGraphics   
         void attach(GLenum location, const RenderTarget* target)
         void DeviceGraphics::setFrameBuffer(const FrameBuffer* fb)
     CCGLView-desktop 
            I am using iOS, so I don't care.



glFramebufferRenderbuffer is used in

    jsb_opengl_manual.cpp
          void WEBGL_framebufferRenderbuffer(GLenum target, GLenum attachment, GLenum renderbuffertarget, GLuint renderbuffer)
    CCRenderTexture.cpp
          void RenderTexture::initFramebuffer()
    DeviceGraphics
          void attach(GLenum location, const RenderTarget* target)
               either RenderBuffer is used or Texture2D is used
    CCEAGLView-ios
         - (BOOL) createAndAttachColorBuffer
         - (BOOL) createAndAttachDepthBuffer
    CCEAGLView-desktop
           I am using iOS, so I don't care.



there are many glGenBuffer scattered in many different places, if we destroy the GLContext, and then reunited the GLContext, then all those buffer should be reinited.

