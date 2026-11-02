## Rive spørgsmål

### hvilken teknologi bygger systemet på

### hvordan implementeres det i DOMén
Rive bruger et element der hedder <canvas> til at implementere deres animationer. og så skal du bruge en .riv fil.
Her er et eksempel på hvordan det kan se ud:
<canvas id="canvas" width="500" height="500"></canvas>
<script src="https://unpkg.com/@rive-app/webgl2@2"></script>
<script>
  new rive.Rive({
    src: "animation.riv",
    canvas: document.getElementById("canvas"),
    autoplay: true
  });
</script>

### er der et API eller Library der kan hjælpe impementation
Ja, rive har deres eget. Det er scriptet i eksemplet ovenfor. Bruger du React, findes der en færdig pakke til det.

### hvilke muligheder er der for implementation
Du kan bruge script tagget ligesom vist ovenfor, ellers kan du bruge en npm-pakke.

### hvilke hosting muligheder er der i forbindelse med systemet
