Platform Specific Compiling
===========================

    void Awake()
    {
        noMouse = false;

        #if UNITY_IPHONE
            Application.targetFrameRate = 30;
            noMouse = true;
        #endif

        #if UNITY_ANDROID
            Application.targetFrameRate = 30;
            noMouse = true;
        #endif

        #if UNITY_EDITOR
            Application.targetFrameRate = 60;
            noMouse = false;
        #endif

        #if UNITY_STANDALONE
            Application.targetFrameRate = 60;
            noMouse = false;
        #endif
		
        #if UNITY_WEBPLAYER
            Application.targetFrameRate = 60;
            noMouse = false;
        #endif
    }

60 FPS can be too much for some mobile devices. Additionally, it chews through battery.

Smart Time Step Design
======================
[http://gafferongames.com/game-physics/fix-your-timestep/](http://gafferongames.com/game-physics/fix-your-timestep/)