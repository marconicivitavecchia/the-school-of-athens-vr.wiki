-  [Controlli sulla mesh](#controlli-sulla-mesh)
   - [Orientamento delle facce](#orientamento-delle-facce)
   - [Origine in 0,0,0](#origine-in-0,0,0)
- [Impostazioni Esportazione FBX](#impostazioni-esportazione-fbx)

***

Una volta creata la mesh principale ci sono vari passaggi per esportare correttamente il modello da Blender:

# Controlli sulla mesh
- ### Orientamento delle facce
Per una corretta visualizzazione del modello sul motore di gioco tutte le facce esterne devono essere orientate correttamente. Verificare l'orientamento delle facce su Blender tramite il menu overlay e spuntando l'opzione "_Face Orientation_". 


<p align="center">
 <img src="https://user-images.githubusercontent.com/90967735/228897903-fb9b702a-3507-46cb-aa92-6704b493f222.png" width="100%" alt="Menu overlays">
 <img src="https://user-images.githubusercontent.com/90967735/228898420-6ee46188-ead9-4390-a122-cfb615e4bdb8.png" width="100%" alt="Casella Face Orientation">
</p>

Ora controllare che nella parte visibile esternamente della mesh **non** ci siano delle facce colorate di rosso. Nel caso siano presenti facce rosse bisognerà girarle in modo che alla fine siano presenti solo facce blu.
<p align="center">
 <img src="https://user-images.githubusercontent.com/90967735/228902781-4b4b6aa8-1616-49fd-becc-8f8fe246b512.png" width="100%" alt="Orientamento delle facce Scorretto">
 <img src="https://user-images.githubusercontent.com/90967735/228903258-ce6e86d1-de23-4d05-8ab5-746bb0be84fb.png" width="100%" alt="Orientamento delle facce corretto">
</p>
</details>

- ### Origine in 0,0,0
Per facilitare il posizionamento dell'oggetto nell'ambiente 3D è necessario che le coordinate del suo punto di origine siano nel punto 0,0,0.
> _//TODO: inserire spiegazione di come verificare l'origine_

# Impostazioni Esportazione FBX