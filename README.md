# Organigrama · Corporación Cultural de Lampa (CCL)

Organigrama interactivo autocontenido (HTML + SVG + fuentes y logotipos embebidos) listo para publicarse en **GitHub Pages** e integrarse en el sitio web de **Ligup**.

## Archivos del repositorio

- `organigrama-ccl.html`: Página completa y autocontenida del organigrama (39 pantallas: organigrama + 38 fichas). Detecta automáticamente cuando se carga dentro de un `<iframe>` para eliminar márgenes/bordes externos y sincronizar su altura con la página contenedora mediante `postMessage`.
- `index.html`: Redirige a `organigrama-ccl.html` para que la URL raíz de GitHub Pages funcione directamente.
- `insertar-en-ligup.html`: Bloque `<iframe>` + ajuste automático de altura listo para pegar en Ligup.
- `organigrama-ccl-fragmento.html`: Variante sin `<html>/<head>/<body>` por si se desea incrustar HTML directo en la página.
- `LEEME-insertar-en-Ligup.txt`: Guía rápida de integración en Ligup.

## Publicación en GitHub Pages

1. Ve a **Settings → Pages** en el repositorio `Theicedk/organigrama-ccl`.
2. En **Build and deployment → Source**, elige **Deploy from a branch**.
3. Selecciona la rama **`main`** y carpeta **`/ (root)`**, y haz clic en **Save**.
4. En ~1 minuto quedará publicado en:
   - `https://theicedk.github.io/organigrama-ccl/organigrama-ccl.html`

## Integración en Ligup

### Opción A (recomendada): Bloque HTML con `<iframe>`

Copia y pega el contenido completo de `insertar-en-ligup.html` en un bloque de código HTML / Insertar código de la página en Ligup:

```html
<div style="width:100%;max-width:1100px;margin:0 auto;">
  <iframe
    id="ccl-organigrama-frame"
    src="https://theicedk.github.io/organigrama-ccl/organigrama-ccl.html"
    title="Organigrama · Corporación Cultural de Lampa"
    loading="lazy"
    style="width:100%;height:620px;min-height:420px;border:0;display:block;background:#fff;"
    allowfullscreen></iframe>
</div>
<script>
(function(){
  var f=document.getElementById("ccl-organigrama-frame");
  if(!f)return;
  var origin="";
  try{origin=new URL(f.src,location.href).origin;}catch(e){}
  function ask(){try{if(f.contentWindow)f.contentWindow.postMessage({type:"ccl-request-height"},origin||"*");}catch(e){}}
  window.addEventListener("message",function(e){
    if(origin&&e.origin!==origin)return;
    var d=e.data;
    if(d&&d.type==="ccl-height"&&typeof d.height==="number"&&d.height>0){
      f.style.height=Math.max(400,Math.ceil(d.height)+2)+"px";
      f.style.overflow="hidden";
    }
  });
  f.addEventListener("load",ask);
  ask();
})();
</script>
```

> **Si Ligup elimina la etiqueta `<script>`:** el `<iframe>` seguirá funcionando de todas formas (sin recortar contenido en móvil gracias al scroll de respaldo). Si el editor solo permite pegar el `<iframe>` sin `<script>`, usa únicamente el bloque `<div><iframe ...></iframe></div>` y ajusta `height: 640px` si deseas más alto por defecto.

### Opción B: Fragmento HTML directo

Si Ligup permite insertar bloques grandes de HTML con `<style>` y `<script>`, pega el contenido de `organigrama-ccl-fragmento.html` (todos los estilos están aislados bajo `#ccl-organigrama`).
