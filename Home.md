Welcome to the europa-square wiki!

## Tasklist
- [x] Selezione camera frontale o posteriore
- [x] Scattare foto (screenshot)
- [x] Gestione video (come texture, interattività, iframe, caricamento via url)
- [x] Gestione superfici gltf
- [ ] Organizzare cartella Esempi
- [ ] Creare componente per screenshot/selfie
- [ ] Creare esempio "master" con tutte le funzioni
- [ ] Abilitare github pages

***

#### Gestire le camere (fronte/retro)

Sembra ci siano vari modi per gestire le camere. Il più affidabile al momento è quello di Fabio Cortés, uno dei membri della community di AR.js che utilizza il sistema dei componenti. Il progetto funzionante è visibile [qui](https://github.com/fcor/arjs-switch-cam)

Altre risorse valide ma no aggiornate sono:

Front or Rear Camera Selection ----> [#86](https://github.com/jeromeetienne/AR.js/issues/86)

Upgrade Browser or use a Polyfill --> [#96](https://github.com/jeromeetienne/AR.js/issues/96)

Automatic Camera Selection -------> [#178](https://github.com/jeromeetienne/AR.js/issues/178) , [#180](https://github.com/jeromeetienne/AR.js/pull/180)

> Fonte: Front and Retro Camera issues [#248](https://github.com/jeromeetienne/AR.js/issues/248)

Qui di seguito il sistema standard di gestione delle camere con l'API Mozilla.

> MDN WebAPI [MediaTrackConstraints.facingMode](https://developer.mozilla.org/en-US/docs/Web/API/MediaTrackConstraints/facingMode)

***

#### Screenshot

La soluzione estratta da questa issue funziona. Il codice per ora è nella cartella esempi, e funziona con un marker Hiro.

Screenshot not working correctly ----> [#358](https://github.com/jeromeetienne/AR.js/issues/358#issuecomment-716137205)

***
#### Gestione video

[Questo](https://www.youtube.com/watch?v=5KjyTU07EHo) video illustra come gestire i video in AFrame con un componente per le funzioni di play/stop. Al momento sembra si stia sviluppando la funzione per integrare i video come texture nei gltf (vedi [qui](https://www.khronos.org/assets/uploads/developers/library/2018-gdc-webgl-and-gltf/glTF-Texture-Transmission-GDC_Mar18.pdf)) ma non è ancora implementata completamente.

Per Europa Square quindi bisognerà posizionare i video in relazione al modello gltf temo. Quanto più vogliamo che la scena si componga in modo dinamico/parametrico, tanto più dovremo "comporla" con i valori di posizione dei tag html.

Gestire individualmente o in maniera dinamica le superfici del gltf quindi **al momento non è possibile**. Un funzionamento del fenere è ottenibile solamente usando le forme primitive di aframe.

***