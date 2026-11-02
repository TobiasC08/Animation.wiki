### hvilken teknologi bygger systemet på

### hvordan implementeres det i DOMén
Du eksportere fra spline og får en URL, og den indsætter du så i et styk HTML.
her er et eksempel: 
<script
  type="module"
  src="https://cdn.spline.design/@splinetool/viewer@<version>/build/spline-viewer.js">
</script>

<spline-viewer
  url="https://prod.spline.design/<id>/scene.splinecode">
</spline-viewer>

### er der et API eller Library der kan hjælpe impementation?
Spline har @splinetool/viewer til almindelig HTML, 
@splinetool/runtime til at styre objekter fra kode og 
@splinetool/react-spline til React.

### hvilke muligheder er der for implementation
<spline-viewer> til almindelig HTML, og den virker i alle frameworks.
iframe. Til platforme som Webflow og Notion. Her bruger du scenens offentlige URL. 
React. Med @splinetool/react-spline. Der findes også en version til Next.js og en til Vue.

### hvilke hosting muligheder er der i forbindelse med systemet
Din hjemmeside. Den ligger du på en webhost, fx din gitHub page.
Din 3D-scene. Spline gør arbejdet for dig. Når du eksporterer får du en hostet URL på prod.spline.design.