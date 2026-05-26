<!DOCTYPE html><html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Evaluación sobre Contratos a Término Fijo</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f4;
      margin: 0;
      padding: 20px;
    }.container {
  max-width: 900px;
  margin: auto;
  background: white;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

h1 {
  text-align: center;
  color: #111;
}

.question {
  margin-bottom: 30px;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 10px;
  background: #fafafa;
}

.question h3 {
  margin-top: 0;
  color: #222;
}

label {
  display: block;
  margin: 10px 0;
  cursor: pointer;
}

textarea {
  width: 100%;
  min-height: 100px;
  border-radius: 8px;
  padding: 10px;
  font-size: 15px;
}

button {
  background: #000;
  color: white;
  border: none;
  padding: 15px 25px;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  width: 100%;
}

button:hover {
  background: #333;
}

.result {
  margin-top: 30px;
  padding: 20px;
  border-radius: 10px;
  background: #eef7ee;
  font-size: 18px;
  display: none;
}

.correct {
  color: green;
  font-weight: bold;
}

.incorrect {
  color: red;
  font-weight: bold;
}

  </style>
</head>
<body>
  <div class="container">
    <h1>Evaluación sobre Contratos a Término Fijo</h1>
    <p><strong>5 preguntas</strong></p><form id="quizForm">

  <div class="question">
    <h3>Pregunta 1 | opción única</h3>
    <p>¿Cuál de las siguientes afirmaciones sobre la validez de un contrato a término fijo es incorrecta?</p>

    <label><input type="radio" name="q1" value="A"> A. La forma escrita es un requisito esencial para su naturaleza de fijo</label>
    <label><input type="radio" name="q1" value="B"> B. La validez de un contrato a término fijo no depende de la forma escrita</label>
    <label><input type="radio" name="q1" value="C"> C. Si no es por escrito, se convierte en indefinido</label>
    <label><input type="radio" name="q1" value="D"> D. Debe ser por escrito para ser válido como fijo</label>
  </div>

  <div class="question">
    <h3>Pregunta 2 | opción única</h3>
    <p>Si un contrato a término fijo no se formaliza por escrito, ¿qué tipo de contrato se considera legalmente?</p>

    <label><input type="radio" name="q2" value="A"> A. Indefinido</label>
    <label><input type="radio" name="q2" value="B"> B. Nulo</label>
    <label><input type="radio" name="q2" value="C"> C. Por obra o labor</label>
    <label><input type="radio" name="q2" value="D"> D. Temporal</label>
  </div>

  <div class="question">
    <h3>Pregunta 3 | opción única</h3>
    <p>¿Qué situación describe un uso indebido de un contrato a término fijo que podría llevar a que se considere indefinido?</p>

    <label><input type="radio" name="q3" value="A"> A. Renovar un contrato a término fijo por un año adicional dentro del límite legal</label>
    <label><input type="radio" name="q3" value="B"> B. Contratar a alguien por 2 años para un puesto que es parte de la estructura permanente de la empresa</label>
    <label><input type="radio" name="q3" value="C"> C. Contratar a alguien por 3 años para un proyecto específico</label>
    <label><input type="radio" name="q3" value="D"> D. Contratar a alguien por 6 meses para reemplazar a una persona en licencia de maternidad</label>
  </div>

  <div class="question">
    <h3>Pregunta 4 | opción única</h3>
    <p>¿Cuál es la duración máxima permitida para un contrato a término fijo según la normativa mencionada?</p>

    <label><input type="radio" name="q4" value="A"> A. 1 año</label>
    <label><input type="radio" name="q4" value="B"> B. 10 años</label>
    <label><input type="radio" name="q4" value="C"> C. 4 años</label>
    <label><input type="radio" name="q4" value="D"> D. 2 años</label>
  </div>

  <div class="question">
    <h3>Pregunta 5 | respuesta corta</h3>
    <p>En caso de despido sin justa causa el último día de un contrato a término fijo, ¿por qué concepto debe pagar indemnización el empleador?</p>
    <textarea id="q5" placeholder="Escribe tu respuesta aquí..."></textarea>
  </div>

  <button type="button" onclick="calificar()">Enviar y Calificar</button>
</form>

<div class="result" id="resultado"></div>

  </div>  <script>
    function calificar() {
      let puntaje = 0;
      let detalle = "";

      const respuestas = {
        q1: 'B',
        q2: 'A',
        q3: 'B',
        q4: 'C'
      };

      for (let key in respuestas) {
        const seleccionada = document.querySelector(`input[name="${key}"]:checked`);

        if (seleccionada && seleccionada.value === respuestas[key]) {
          puntaje++;
          detalle += `<p class="correct">${key.toUpperCase()}: Correcta ✅</p>`;
        } else {
          detalle += `<p class="incorrect">${key.toUpperCase()}: Incorrecta ❌</p>`;
        }
      }

      const respuesta5 = document.getElementById('q5').value.toLowerCase();

      if (
        respuesta5.includes('indemnización') ||
        respuesta5.includes('salarios') ||
        respuesta5.includes('tiempo faltante')
      ) {
        puntaje++;
        detalle += `<p class="correct">Q5: Correcta ✅</p>`;
      } else {
        detalle += `<p class="incorrect">Q5: Incorrecta ❌</p>`;
      }

      const resultado = document.getElementById('resultado');
      resultado.style.display = 'block';
      resultado.innerHTML = `
        <h2>Resultado Final</h2>
        <p>Tu puntaje fue: <strong>${puntaje}/5</strong></p>
        ${detalle}
      `;
    }
  </script></body>
</html># encuesta.htm