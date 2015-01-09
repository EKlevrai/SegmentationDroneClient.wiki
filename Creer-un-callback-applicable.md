Pour créer un callback :  
    - on utilise l'interface model.CallbackAdapter pour creer une classe qui l'implémente  
    - on implémente cette interface pour définir les fonctions à utiliser lors des evenements propre à socket.io  
    - on utilise la fonction **start(model.CallbackAdapter)** de la classe socket.SocketMessage et on definit la classe implémentant model.CallbackAdapter dans les arguments.
    
    Et voilà, vos callback sont implémentés !