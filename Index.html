<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bestattungsfinder</title>

<style>
body {
  margin: 0;
  font-family: Georgia, serif;
  background: #f5efe4;
  color: #183d32;
  padding: 20px;
}

.app {
  max-width: 760px;
  margin: 40px auto;
}

.card {
  display: none;
  background: white;
  padding: 40px;
  border-radius: 28px;
  box-shadow: 0 20px 50px rgba(0,0,0,0.12);
}

.card.active {
  display: block;
}

h1 {
  font-size: 48px;
}

h2 {
  font-size: 34px;
}

p {
  font-size: 18px;
  line-height: 1.5;
}

button, .cta {
  background: #183d32;
  color: white;
  border: none;
  padding: 15px 24px;
  border-radius: 999px;
  font-size: 17px;
  cursor: pointer;
  margin-top: 12px;
  text-decoration: none;
  display: inline-block;
}

button:hover, .cta:hover {
  background: #245847;
}

button:disabled {
  opacity: 0.4;
}

.secondary {
  background: white;
  color: #183d32;
  border: 1px solid #183d32;
}

.answer {
  border: 1px solid #ddd4c7;
  padding: 16px;
  border-radius: 16px;
  margin-bottom: 12px;
  cursor: pointer;
  background: #fffaf2;
  font-size: 18px;
}

.answer.selected {
  background: #183d32;
  color: white;
}

.progress {
  height: 10px;
  background: #e8dfd2;
  border-radius: 999px;
  overflow: hidden;
  margin-bottom: 25px;
}

#progressBar {
  height: 100%;
  width: 0;
  background: #183d32;
}

.nav {
  display: flex;
  justify-content: space-between;
  gap: 12px;
}

label {
  display: block;
  margin-bottom: 16px;
  font-size: 16px;
}

input {
  width: 100%;
  padding: 14px;
  margin-top: 6px;
  border-radius: 12px;
  border: 1px solid #ccc;
  font-size: 16px;
}

.checkbox {
  display: flex;
  gap: 10px;
  font-size: 14px;
}

.checkbox input {
  width: auto;
}

.recommendation {
  background: #fffaf2;
  padding: 20px;
  border-radius: 18px;
  margin-bottom: 14px;
}

.recommendation strong {
  font-size: 22px;
}

.contact-box {
  background: #183d32;
  color: white;
  padding: 24px;
  border-radius: 20px;
  margin-top: 25px;
}

.contact-box h3 {
  color: white;
}

.contact-box .cta {
  background: white;
  color: #183d32;
}

.badge {
  background: #183d32;
  color: white;
  display: inline-block;
  padding: 8px 14px;
  border-radius: 999px;
  margin-bottom: 18px;
}
</style>
</head>

<body>

<main class="app">

<section id="start" class="card active">
  <div class="badge">Bestattungen Werner Georg</div>
  <h1>Welche Bestattungsart passt zu Ihnen?</h1>
  <p>
    Beantworten Sie wenige Fragen und erhalten Sie eine erste Orientierung,
    welche Grabstelle oder Bestattungsform zu Ihren Wünschen passt.
  </p>
  <button id="startBtn">Test starten</button>
</section>

<section id="quiz" class="card">
  <div id="progressText">Frage 1 von 12</div>
  <div class="progress">
    <div id="progressBar"></div>
  </div>

  <h2 id="questionTitle"></h2>
  <div id="answers"></div>

  <div class="nav">
    <button id="backBtn" class="secondary">Zurück</button>
    <button id="nextBtn" disabled>Weiter</button>
  </div>
</section>

<section id="lead" class="card">
  <h2>Fast geschafft</h2>
  <p>
    Tragen Sie kurz Ihre Kontaktdaten ein, damit wir die Auswertung anzeigen
    und Sie auf Wunsch persönlich beraten können.
  </p>

  <form id="leadForm">
    <label>
      Name
      <input type="text" id="name" required placeholder="Ihr Name">
    </label>

    <label>
      E-Mail
      <input type="email" id="email" required placeholder="ihre@email.de">
    </label>

    <label class="checkbox">
      <input type="checkbox" required>
      <span>
        Ich bin einverstanden, dass meine Angaben zur Auswertung und Kontaktaufnahme verwendet werden.
      </span>
    </label>

    <button type="submit">Auswertung anzeigen</button>
  </form>
</section>

<section id="result" class="card">
  <div class="badge">Ihre Empfehlung</div>
  <h2 id="resultHeadline"></h2>
  <p>
    Die folgende Auswertung ist eine erste Orientierung und ersetzt keine persönliche Beratung.
  </p>

  <div id="recommendations"></div>

  <div class="contact-box">
    <h3>Persönliche Beratung gewünscht?</h3>
    <p>
      Wir erklären Ihnen gern, welche Möglichkeiten es in Hannover und Umgebung gibt.
    </p>
    <a class="cta" href="mailto:info@bestattungen-georg.de">
      Beratung anfragen
    </a>
  </div>

  <button id="restartBtn" class="secondary">Test neu starten</button>
</section>

</main>

<script>
const questions = [
  {
    text: "Ist Ihnen ein fester Ort für Besuche und Erinnerungen wichtig?",
    answers: [
      { text: "Ja, unbedingt", scores: { erd: 3, kolumbarium: 3, urnen: 2, baum: 2 } },
      { text: "Eher ja", scores: { kolumbarium: 2, urnen: 2, baum: 2, erd: 1 } },
      { text: "Eher nein", scores: { see: 2, baum: 2, anonym: 2 } },
      { text: "Nein", scores: { see: 3, anonym: 3 } }
    ]
  },
  {
    text: "Wie wichtig ist Ihnen möglichst wenig Grabpflege?",
    answers: [
      { text: "Sehr wichtig", scores: { see: 3, kolumbarium: 3, urnen: 3, baum: 3, anonym: 3 } },
      { text: "Eher wichtig", scores: { kolumbarium: 2, urnen: 2, baum: 2 } },
      { text: "Nicht so wichtig", scores: { erd: 2 } },
      { text: "Grabpflege gehört für uns dazu", scores: { erd: 3 } }
    ]
  },
  {
    text: "Soll die Grabstelle individuell gestaltet werden können?",
    answers: [
      { text: "Ja, möglichst frei", scores: { erd: 3 } },
      { text: "Ein wenig Individualität reicht", scores: { kolumbarium: 2, urnen: 2, baum: 1 } },
      { text: "Das ist uns nicht wichtig", scores: { see: 2, anonym: 2, urnen: 1 } },
      { text: "Lieber schlicht und gepflegt", scores: { kolumbarium: 2, urnen: 3, baum: 2 } }
    ]
  },
  {
    text: "Gibt es eine besondere Verbindung zur Natur?",
    answers: [
      { text: "Ja, sehr", scores: { baum: 4, see: 2 } },
      { text: "Eher ja", scores: { baum: 3, urnen: 1 } },
      { text: "Eher nein", scores: { kolumbarium: 2, erd: 1 } },
      { text: "Nein", scores: { kolumbarium: 2, erd: 2 } }
    ]
  },
  {
    text: "Wäre eine Bestattung auf See vorstellbar?",
    answers: [
      { text: "Ja, auf jeden Fall", scores: { see: 5 } },
      { text: "Vielleicht", scores: { see: 2, baum: 1 } },
      { text: "Eher nicht", scores: { erd: 1, kolumbarium: 1, urnen: 1 } },
      { text: "Nein", scores: { erd: 2, kolumbarium: 2, urnen: 2 } }
    ]
  },
  {
    text: "Möchten Sie später gemeinsam mit Partner oder Familie an einem Ort ruhen?",
    answers: [
      { text: "Ja, das ist wichtig", scores: { erd: 3, kolumbarium: 2, baum: 2 } },
      { text: "Vielleicht", scores: { kolumbarium: 2, baum: 1, erd: 1 } },
      { text: "Nein", scores: { see: 2, anonym: 2 } },
      { text: "Unsicher", scores: { kolumbarium: 1, urnen: 1, baum: 1 } }
    ]
  },
  {
    text: "Welche Rolle spielen die Kosten?",
    answers: [
      { text: "Eine große Rolle", scores: { urnen: 3, anonym: 3, see: 1 } },
      { text: "Sie sollten überschaubar bleiben", scores: { urnen: 2, baum: 2, kolumbarium: 1 } },
      { text: "Es darf kosten, wenn es passt", scores: { erd: 2, kolumbarium: 2, baum: 1 } },
      { text: "Kosten sind nicht entscheidend", scores: { erd: 3, kolumbarium: 2 } }
    ]
  },
  {
    text: "Wie wichtig ist Ihnen Tradition?",
    answers: [
      { text: "Sehr wichtig", scores: { erd: 4 } },
      { text: "Eher wichtig", scores: { erd: 2, kolumbarium: 1 } },
      { text: "Wir sind offen für moderne Formen", scores: { baum: 2, kolumbarium: 2, urnen: 2 } },
      { text: "Wir möchten bewusst etwas anderes", scores: { see: 3, baum: 3, anonym: 1 } }
    ]
  },
  {
    text: "Soll die Grabstelle möglichst anonym sein?",
    answers: [
      { text: "Ja", scores: { anonym: 5, see: 2 } },
      { text: "Eher ja", scores: { anonym: 3, urnen: 2 } },
      { text: "Eher nein", scores: { baum: 1, kolumbarium: 1, urnen: 1 } },
      { text: "Nein, der Name soll sichtbar sein", scores: { erd: 2, kolumbarium: 2, baum: 2, urnen: 2 } }
    ]
  },
  {
    text: "Was soll der Ort vor allem ausstrahlen?",
    answers: [
      { text: "Ruhe und Natur", scores: { baum: 4, see: 2 } },
      { text: "Würde und Tradition", scores: { erd: 3, kolumbarium: 2 } },
      { text: "Schlichtheit und Pflegefreiheit", scores: { urnen: 3, kolumbarium: 2, anonym: 2 } },
      { text: "Weite und Freiheit", scores: { see: 4 } }
    ]
  },
  {
    text: "Wie oft würden Angehörige die Grabstelle vermutlich besuchen?",
    answers: [
      { text: "Regelmäßig", scores: { erd: 3, kolumbarium: 2, urnen: 2 } },
      { text: "Ab und zu", scores: { baum: 2, kolumbarium: 2, urnen: 2 } },
      { text: "Selten", scores: { see: 2, anonym: 2, baum: 1 } },
      { text: "Schwer einzuschätzen", scores: { urnen: 2, kolumbarium: 1, baum: 1 } }
    ]
  },
  {
    text: "Was passt am ehesten zu Ihrem Gefühl?",
    answers: [
      { text: "Ein klassischer Friedhof gibt Halt", scores: { erd: 4, urnen: 2 } },
      { text: "Ein Baum als Erinnerungsort fühlt sich richtig an", scores: { baum: 5 } },
      { text: "Ein geschützter Ort wie ein Kolumbarium spricht uns an", scores: { kolumbarium: 5 } },
      { text: "Wir möchten möglichst wenig Ort und Verpflichtung", scores: { see: 3, anonym: 3 } }
    ]
  }
];

const types = {
  erd: {
    name: "Erdbestattung / Familiengrab",
    icon: "🪦",
    text: "Ein fester, traditioneller Ort mit Raum für Gestaltung und Familiengeschichte."
  },
  baum: {
    name: "Baumbestattung",
    icon: "🌳",
    text: "Naturnah, ruhig und meist pflegearm. Passend bei Naturverbundenheit."
  },
  see: {
    name: "Seebestattung",
    icon: "⚓",
    text: "Pflegefrei, frei und mit besonderer Verbindung zum Wasser."
  },
  kolumbarium: {
    name: "Kolumbarium",
    icon: "🏛️",
    text: "Ein geschützter, gepflegter Ort für Urnen. Modern und würdevoll."
  },
  urnen: {
    name: "Urnengemeinschaftsanlage",
    icon: "🕯️",
    text: "Pflegefrei, schlicht und dennoch mit würdigem Erinnerungsort."
  },
  anonym: {
    name: "Anonyme oder teilanonyme Grabstelle",
    icon: "🤍",
    text: "Zurückhaltend und pflegefrei, ohne klassische Grabpflege."
  }
};

let currentQuestion = 0;
let selectedAnswers = [];

const start = document.getElementById("start");
const quiz = document.getElementById("quiz");
const lead = document.getElementById("lead");
const result = document.getElementById("result");

const startBtn = document.getElementById("startBtn");
const questionTitle = document.getElementById("questionTitle");
const answers = document.getElementById("answers");
const progressText = document.getElementById("progressText");
const progressBar = document.getElementById("progressBar");
const backBtn = document.getElementById("backBtn");
const nextBtn = document.getElementById("nextBtn");
const leadForm = document.getElementById("leadForm");
const recommendations = document.getElementById("recommendations");
const resultHeadline = document.getElementById("resultHeadline");
const restartBtn = document.getElementById("restartBtn");

function show(section) {
  start.classList.remove("active");
  quiz.classList.remove("active");
  lead.classList.remove("active");
  result.classList.remove("active");
  section.classList.add("active");
}

function renderQuestion() {
  const q = questions[currentQuestion];
  questionTitle.textContent = q.text;
  progressText.textContent = "Frage " + (currentQuestion + 1) + " von " + questions.length;
  progressBar.style.width = ((currentQuestion + 1) / questions.length * 100) + "%";

  answers.innerHTML = "";

  q.answers.forEach((answer, index) => {
    const div = document.createElement("div");
    div.className = "answer";
    div.textContent = answer.text;

    if (selectedAnswers[currentQuestion] === index) {
      div.classList.add("selected");
    }

    div.onclick = function() {
      selectedAnswers[currentQuestion] = index;
      nextBtn.disabled = false;
      renderQuestion();
    };

    answers.appendChild(div);
  });

  backBtn.style.visibility = currentQuestion === 0 ? "hidden" : "visible";
  nextBtn.disabled = selectedAnswers[currentQuestion] === undefined;
  nextBtn.textContent = currentQuestion === questions.length - 1 ? "Zur Auswertung" : "Weiter";
}

function calculateScores() {
  const scores = {
    erd: 0,
    baum: 0,
    see: 0,
    kolumbarium: 0,
    urnen: 0,
    anonym: 0
  };

  selectedAnswers.forEach((answerIndex, questionIndex) => {
    const answer = questions[questionIndex].answers[answerIndex];

    for (let key in answer.scores) {
      scores[key] += answer.scores[key];
    }
  });

  const maxScore = Math.max(...Object.values(scores));

  return Object.entries(scores)
    .map(([key, value]) => ({
      key: key,
      value: value,
      percent: Math.round((value / maxScore) * 100)
    }))
    .sort((a, b) => b.value - a.value)
    .slice(0, 3);
}

function renderResult() {
  const name = document.getElementById("name").value.trim();
  const results = calculateScores();

  resultHeadline.textContent = name
    ? name + ", diese Bestattungsarten passen am ehesten"
    : "Diese Bestattungsarten passen am ehesten";

  recommendations.innerHTML = "";

  results.forEach((item, index) => {
    const type = types[item.key];

    const div = document.createElement("div");
    div.className = "recommendation";
    div.innerHTML =
      "<strong>" + (index + 1) + ". " + type.icon + " " + type.name + "</strong>" +
      "<p><b>" + item.percent + "% Übereinstimmung</b></p>" +
      "<p>" + type.text + "</p>";

    recommendations.appendChild(div);
  });
}

startBtn.onclick = function() {
  show(quiz);
  renderQuestion();
};

backBtn.onclick = function() {
  if (currentQuestion > 0) {
    currentQuestion--;
    renderQuestion();
  }
};

nextBtn.onclick = function() {
  if (currentQuestion < questions.length - 1) {
    currentQuestion++;
    renderQuestion();
  } else {
    show(lead);
  }
};

leadForm.onsubmit = function(event) {
  event.preventDefault();
  renderResult();
  show(result);
};

restartBtn.onclick = function() {
  currentQuestion = 0;
  selectedAnswers = [];
  leadForm.reset();
  show(start);
};
</script>

</body>
</html>
