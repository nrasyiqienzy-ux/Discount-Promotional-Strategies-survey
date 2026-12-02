
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Consumer Purchasing Behaviour Survey</title>

<style>
* {
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #f3f5fb;
  color: #263248;
  margin: 0;
  padding: 25px 12px;
}

.container {
  max-width: 750px;
  margin: auto;
}

.header {
  background: #344c91;
  color: white;
  padding: 35px 25px;
  border-radius: 14px;
  text-align: center;
}

.header h1 {
  font-size: 25px;
  line-height: 1.4;
}

.header p {
  line-height: 1.6;
}

.section {
  background: white;
  padding: 25px;
  margin-top: 20px;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.05);
}

h2 {
  color: #344c91;
  font-size: 19px;
}

label {
  display: block;
  margin: 15px 0 7px;
  font-weight: bold;
}

input[type="text"],
select {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccd2df;
  border-radius: 7px;
  background: white;
  font-size: 15px;
}

.question {
  padding: 16px 0;
  border-bottom: 1px solid #e8eaf0;
}

.question p {
  font-weight: 600;
  line-height: 1.5;
}

.options {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 12px;
}

.options label {
  font-weight: normal;
  margin: 0;
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 14px;
}

button {
  width: 100%;
  background: #344c91;
  color: white;
  padding: 15px;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  margin-top: 15px;
}

button:hover {
  background: #26396f;
}

.note {
  color: #647087;
  font-size: 13px;
  line-height: 1.6;
}

#message {
  text-align: center;
  font-weight: bold;
  margin-top: 15px;
}

footer {
  text-align: center;
  color: #7a8292;
  font-size: 12px;
  padding: 25px;
}
</style>
</head>

<body>
<div class="container">

<div class="header">
  <h1>Consumer Purchasing Behaviour Survey</h1>
  <p><strong>Research Title:</strong><br>
  The Influence of Discounts and Promotional Strategies on Consumer Purchasing Decisions</p>
  <p>This survey aims to examine how discounts and promotional strategies influence consumer purchasing decisions.</p>
</div>

<form id="surveyForm">

<div class="section">
  <h2>Introduction and Consent</h2>
  <p class="note">
  This questionnaire is conducted for academic purposes.
  Your participation is voluntary. Your answers will be kept
  confidential and analysed in aggregate. Please do not include
  your name or other identifying information.
  </p>

  <label>
    <input type="checkbox" name="consent" value="Yes" required>
    I voluntarily agree to participate in this survey.
  </label>
</div>

<div class="section">
  <h2>Section A: Demographic Information</h2>

  <label>1. Age</label>
  <select name="age" required>
    <option value="">Select your age group</option>
    <option>Below 18</option>
    <option>18–24</option>
    <option>25–34</option>
    <option>35–44</option>
    <option>45 and above</option>
  </select>

  <label>2. Gender</label>
  <select name="gender" required>
    <option value="">Select gender</option>
    <option>Male</option>
    <option>Female</option>
    <option>Prefer not to say</option>
  </select>

  <label>3. How often do you shop?</label>
  <select name="shopping_frequency" required>
    <option value="">Select frequency</option>
    <option>Daily</option>
    <option>Weekly</option>
    <option>Monthly</option>
    <option>Occasionally</option>
  </select>

  <label>4. Where do you usually shop?</label>
  <select name="shopping_platform" required>
    <option value="">Select platform</option>
    <option>Online shopping</option>
    <option>Physical stores</option>
    <option>Both online and physical stores</option>
  </select>
</div>

<div class="section">
  <h2>Section B: Influence of Discounts</h2>
  <p class="note">Please indicate your level of agreement with each statement.</p>
  <div id="discountQuestions"></div>
</div>

<div class="section">
  <h2>Section C: Influence of Promotional Strategies</h2>
  <p class="note">Please indicate your level of agreement with each statement.</p>
  <div id="promotionQuestions"></div>
</div>

<div class="section">
  <h2>Section D: Consumer Purchasing Decisions</h2>
  <p class="note">Please indicate your level of agreement with each statement.</p>
  <div id="purchaseQuestions"></div>
</div>

<div class="section">
  <h2>Final Submission</h2>
  <p class="note">
  Thank you for taking the time to participate in this survey.
  Your contribution is greatly appreciated.
  </p>
  <button type="submit" id="submitBtn">Submit Survey</button>
  <p id="message"></p>
</div>

</form>

<footer>
  Academic Research Survey | Consumer Purchasing Behaviour
</footer>

</div>

<script>
const scale = [
  "Strongly Disagree",
  "Disagree",
  "Neutral",
  "Agree",
  "Strongly Agree"
];

const sections = {
  discountQuestions: [
    "Discounts encourage me to purchase products.",
    "I am more likely to buy products when discounts are offered.",
    "Price reductions influence my purchasing decisions.",
    "I tend to purchase more products during discount periods."
  ],

  promotionQuestions: [
    "Buy One Get One Free promotions attract me.",
    "Limited-time promotions encourage me to purchase immediately.",
    "Free shipping promotions influence my shopping decisions.",
    "Voucher discounts encourage me to spend more.",
    "Flash sales influence my purchasing behaviour."
  ],

  purchaseQuestions: [
    "I often make purchases because of promotional offers.",
    "I am willing to switch brands when another brand offers better discounts.",
    "Promotions influence my choice between similar products.",
    "I sometimes purchase products that I did not initially plan to buy because of discounts.",
    "Overall, discounts and promotional strategies influence my purchasing decisions."
  ]
};

Object.entries(sections).forEach(([sectionId, questions]) => {
  const container = document.getElementById(sectionId);

  questions.forEach((question, index) => {
    const questionNumber = index + 1;
    const questionBox = document.createElement("div");
    questionBox.className = "question";

    const title = document.createElement("p");
    title.textContent = questionNumber + ". " + question;
    questionBox.appendChild(title);

    const options = document.createElement("div");
    options.className = "options";

    scale.forEach((answer, scaleIndex) => {
      const label = document.createElement("label");
      const radio = document.createElement("input");

      radio.type = "radio";
      radio.name = sectionId + "_" + questionNumber;
      radio.value = scaleIndex + 1;
      radio.required = true;

      label.appendChild(radio);
      label.appendChild(document.createTextNode(answer));
      options.appendChild(label);
    });

    questionBox.appendChild(options);
    container.appendChild(questionBox);
  });
});

// Google Apps Script URL will be added later.
const SCRIPT_URL = "PASTE_YOUR_GOOGLE_APPS_SCRIPT_URL_HERE";

document.getElementById("surveyForm").addEventListener("submit", async function(event) {
  event.preventDefault();

  if (!this.reportValidity()) return;

  if (SCRIPT_URL === "PASTE_YOUR_GOOGLE_APPS_SCRIPT_URL_HERE") {
    document.getElementById("message").textContent =
      "Your survey design is ready. Google Sheets connection is not set up yet.";
    return;
  }

  const button = document.getElementById("submitBtn");
  const message = document.getElementById("message");

  button.disabled = true;
  button.textContent = "Submitting...";

  const data = new URLSearchParams(new FormData(this));

  try {
    await fetch(SCRIPT_URL, {
      method: "POST",
      mode: "no-cors",
      body: data
    });

    message.textContent =
      "Thank you! Your response has been submitted. Please contact the researcher if you encounter any issue.";

    this.reset();
  } catch (error) {
    message.textContent =
      "Submission failed. Please check your internet connection and try again.";
  } finally {
    button.disabled = false;
    button.textContent = "Submit Survey";
  }
});
</script>
</body>
</html>
