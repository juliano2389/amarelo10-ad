# amarelo10-ad
amerelodobrasil
<!-- ...existing code... -->
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Macros por Foto — Protótipo</title>
  <style>
    body{font-family:Segoe UI, Roboto, Arial; max-width:880px;margin:24px auto;padding:12px;color:#111}
    h1{font-size:1.4rem;margin-bottom:8px}
    .row{display:flex;gap:12px;align-items:flex-start}
    .col{flex:1}
    img#preview{max-width:100%;border:1px solid #ddd;padding:6px;background:#fafafa}
    button, input[type=file]{margin-top:8px}
    .result{margin-top:12px;padding:12px;border-radius:6px;background:#f3f7ff;border:1px solid #d6e0ff}
    table{width:100%;border-collapse:collapse}
    th,td{padding:6px;text-align:left;border-bottom:1px solid #eee}
    small{color:#666}
  </style>
  <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@3.21.0/dist/tf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/@tensorflow-models/mobilenet@2.1.0/dist/mobilenet.min.js"></script>
</head>
<body>
  <h1>Estimativa de macronutrientes a partir de uma foto (protótipo)</h1>
  <p>Envie uma foto do alimento; o modelo sugere o rótulo e calculamos macros aproximados por peso.</p>

  <div class="row">
    <div class="col">
      <input type="file" accept="image/*" id="file" />
      <br/>
      <button id="useCamera">Usar câmera</button>
      <button id="classifyBtn" disabled>Detectar e Calcular</button>
      <div style="margin-top:10px">
        <label for="grams">Quantidade (g): </label>
        <input id="grams" type="number" value="100" min="1" style="width:100px" />
        <small> (usa 100g por padrão)</small>
      </div>
      <div id="status" style="margin-top:8px;color:#666">Aguardando imagem...</div>
    </div>

    <div class="col">
      <img id="preview" alt="preview" />
    </div>
  </div>

  <div id="result" class="result" style="display:none">
    <strong>Identificação:</strong> <span id="label"></span> <small id="score"></small>
    <div id="nutrTable"></div>
    <div style="margin-top:8px;color:#666"><em>Observação:</em> estimativas aproximadas; não substituem orientação profissional.</div>
  </div>

  <script>
    // mapeamento simples (valores por 100g) — aproximados
    const NUT_TABLE = {
      apple: { kcal:52, protein:0.26, carbs:14, fat:0.17 },
      banana: { kcal:89, protein:1.09, carbs:23, fat:0.33 },
      orange: { kcal:47, protein:0.94, carbs:12, fat:0.12 },
      potato: { kcal:77, protein:2.02, carbs:17, fat:0.1 },
      rice: { kcal:130, protein:2.69, carbs:28, fat:0.28 },
      pasta: { kcal:131, protein:5, carbs:25, fat:1.1 },
      bread: { kcal:265, protein:9, carbs:49, fat:3.2 },
      pizza: { kcal:266, protein:11, carbs:33, fat:10 },
      egg: { kcal:155, protein:13, carbs:1.1, fat:11 },
      chicken: { kcal:239, protein:27.3, carbs:0, fat:13.6 },
      beef: { kcal:250, protein:26, carbs:0, fat:15 },
      fish: { kcal:206, protein:22, carbs:0, fat:12 },
      cheese: { kcal:402, protein:25, carbs:1.3, fat:33 },
      milk: { kcal:42, protein:3.4, carbs:5, fat:1 },
      salad: { kcal:15, protein:1.4, carbs:2.9, fat:0.2 },
      avocado: { kcal:160, protein:2, carbs:9, fat:15 },
      donut: { kcal:452, protein:4.9, carbs:51, fat:25 }
    };

    // heurística simples: busca palavra-chave no rótulo retornado pelo MobileNet
    function mapLabelToFood(label){
      const l = label.toLowerCase();
      if (l.includes('apple') || l.includes('granny smith') ) return 'apple';
      if (l.includes('banana')) return 'banana';
      if (l.includes('orange')) return 'orange';
      if (l.includes('potato') || l.includes('french fries') || l.includes('mashed potato')) return 'potato';
      if (l.includes('rice')) return 'rice';
      if (l.includes('spaghetti') || l.includes('pasta') || l.includes('macaroni')) return 'pasta';
      if (l.includes('bagel') || l.includes('bread') || l.includes('brioche')) return 'bread';
      if (l.includes('pizza')) return 'pizza';
      if (l.includes('egg')) return 'egg';
      if (l.includes('chicken') || l.includes('rooster')) return 'chicken';
      if (l.includes('beef') || l.includes('cow')) return 'beef';
      if (l.includes('salmon') || l.includes('tuna') || l.includes('fish')) return 'fish';
      if (l.includes('cheese')) return 'cheese';
      if (l.includes('milk') || l.includes('dairy')) return 'milk';
      if (l.includes('salad') || l.includes('lettuce')) return 'salad';
      if (l.includes('avocado')) return 'avocado';
      if (l.includes('doughnut') || l.includes('donut')) return 'donut';
      return null;
    }

    let net;
    const preview = document.getElementById('preview');
    const fileInput = document.getElementById('file');
    const classifyBtn = document.getElementById('classifyBtn');
    const status = document.getElementById('status');
    const labelEl = document.getElementById('label');
    const scoreEl = document.getElementById('score');
    const nutrTable = document.getElementById('nutrTable');
    const resultBox = document.getElementById('result');
    const gramsInput = document.getElementById('grams');
    const useCameraBtn = document.getElementById('useCamera');

    // carregar modelo
    (async function loadModel(){
      status.textContent = 'Carregando modelo (pode demorar)...';
      net = await mobilenet.load();
      status.textContent = 'Modelo carregado. Envie uma imagem.';
    })();

    fileInput.addEventListener('change', e=>{
      const f = e.target.files[0];
      if (!f) return;
      const url = URL.createObjectURL(f);
      preview.src = url;
      classifyBtn.disabled = false;
      status.textContent = 'Imagem pronta. Clique "Detectar e Calcular".';
      resultBox.style.display = 'none';
    });

    useCameraBtn.addEventListener('click', async ()=>{
      // abrir câmera (getUserMedia)
      try{
        const stream = await navigator.mediaDevices.getUserMedia({video:true});
        const video = document.createElement('video');
        video.autoplay = true;
        video.srcObject = stream;
        // mostrar preview temporário
        const w = 320;
        const h = 240;
        video.width = w; video.height = h;
        preview.srcObject = stream;
        preview.onload = ()=>{};
        classifyBtn.disabled = false;
        status.textContent = 'Câmera ativa. Faça uma foto e clique "Detectar e Calcular".';
        // substituir por snapshot no momento da classificação
        classifyBtn.dataset.camera = '1';
        classifyBtn._video = video;
      }catch(err){
        status.textContent = 'Erro ao acessar câmera: ' + (err.message || err);
      }
    });

    classifyBtn.addEventListener('click', async ()=>{
      if (!net) return;
      status.textContent = 'Classificando...';
      classifyBtn.disabled = true;

      // preparar elemento para classificação
      let imgForClassify;
      if (classifyBtn.dataset.camera === '1' && classifyBtn._video){
        // tirar snapshot do vídeo
        const v = classifyBtn._video;
        const canvas = document.createElement('canvas');
        canvas.width = v.videoWidth || 320;
        canvas.height = v.videoHeight || 240;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(v, 0, 0, canvas.width, canvas.height);
        imgForClassify = canvas;
        // also update preview to frozen pic
        preview.src = canvas.toDataURL('image/png');
        // stop streams
        const tracks = preview.srcObject?.getTracks?.() || [];
        tracks.forEach(t=>t.stop?.());
        preview.srcObject = null;
        classifyBtn.dataset.camera = '0';
      } else {
        imgForClassify = preview;
      }

      try{
        const predictions = await net.classify(imgForClassify, 5);
        const top = predictions[0];
        labelEl.textContent = top.className;
        scoreEl.textContent = `(${(top.probability*100).toFixed(1)}%)`;

        // mapear e mostrar macros
        const mapped = mapLabelToFood(top.className);
        const grams = Math.max(1, Number(gramsInput.value || 100));
        if (mapped && NUT_TABLE[mapped]){
          const base = NUT_TABLE[mapped];
          const factor = grams / 100;
          const calc = {
            kcal: (base.kcal * factor).toFixed(0),
            protein: (base.protein * factor).toFixed(1),
            carbs: (base.carbs * factor).toFixed(1),
            fat: (base.fat * factor).toFixed(1)
          };
          nutrTable.innerHTML = `
            <table>
              <tr><th>Quantidade</th><th>Valor</th></tr>
              <tr><td>Porção</td><td>${grams} g</td></tr>
              <tr><td>Calorias</td><td>${calc.kcal} kcal</td></tr>
              <tr><td>Proteína</td><td>${calc.protein} g</td></tr>
              <tr><td>Carboidratos</td><td>${calc.carbs} g</td></tr>
              <tr><td>Gordura</td><td>${calc.fat} g</td></tr>
            </table>
          `;
        } else {
          nutrTable.innerHTML = `<div><strong>Alimento não reconhecido com confiança.</strong><br>Tente outra foto ou ajuste a porção manualmente.</div>`;
        }

        resultBox.style.display = 'block';
        status.textContent = 'Pronto.';
      }catch(err){
        status.textContent = 'Erro durante classificação: ' + (err.message || err);
      }finally{
        classifyBtn.disabled = false;
      }
    });
  </script>
</body>
</html>
<!-- ...existing code... -->
