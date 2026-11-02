### hvilken teknologi bygger systemet på


### hvordan implementeres det i DOMén
Basicly det samme som med splice, du kan fx bruge dette eksempel:
<script
  src="https://unpkg.com/@lottiefiles/dotlottie-wc@latest/dist/dotlottie-wc.js"
  type="module">
</script>

<dotlottie-wc
  src="https://lottie.host/din-animation.lottie"
  autoplay
  loop>
</dotlottie-wc>

### er der et API eller Library der kan hjælpe impementation
Ja (dotlottie-wc) i eksemplet ovenfor. LottieFile anbefaler det nu. Det virker med både gamle JSON-filer og det nye .lottie-format.

### hvilke muligheder er der for implementation
Uden kode. På sider som Notion, WordPress og Medium kan du indsætte et link til animationen.
Ellers kan du bare gøre som eksemplet ovenfor.

### hvilke hosting muligheder er der i forbindelse med systemet
Hos LottieFiles: Du kan uploade eller vælge en animation og hente en URL direkte fra LottieFiles. Så ligger filen hos dem, ligesom med Spline. 

Hos dig selv: Du kan lægge .lottie- eller .json-filen ved siden af din HTML-fil og skrive filnavnet i src, ligesom med Rive.