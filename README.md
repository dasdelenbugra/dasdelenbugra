# Buğra Daşdelen

Junior AI engineer. I build software in which a model does part of the work (a language model
that investigates server logs, a detector that counts a store shelf, a phone camera that reads a
price tag) and I measure whether it works before I say that it does.

Aydın, Türkiye · open to remote work ·
[LinkedIn](https://www.linkedin.com/in/dasdelenbugra/) ·
[Email](mailto:dasdelenbugra938@gmail.com)

## Projects

### [Casefile](https://github.com/dasdelenbugra/casefile)

Ask a web server's logs questions in plain language and get an answer in which every number links
to the query that produced it. A small local model investigates Apache logs through read-only query
tools; afterwards, code traces each count, IP address and timestamp in its answer back to the tool
result that holds it, and flags any number that no query returned. Six evaluation runs are in the
repository, each with a hand-review note, including a change that fixed one question and broke
another.

`Python` `FastAPI` `Ollama` `SQLite` `Next.js` `TypeScript`

### [Item Counter](https://github.com/dasdelenbugra/item-counter) · [live demo](https://item-counter-jade.vercel.app)

Counts the products on a store shelf from a single photo and names them. A language model on its
own counted the same photo as 124, 115 and 127, so counting runs on a YOLO11 detector in the
browser, which gives the same count every time, and Gemini only reads the brands and product names.

`YOLO11` `ONNX Runtime Web` `Gemini` `Next.js` `Python`

### [Market Rehberim](https://github.com/dasdelenbugra/market-rehberim)

Started as my graduation project; now an Android app with its own backend. It compares a product's
price across seven national supermarket chains in all 81 provinces and local markets where they are
listed, splits a shopping basket across stores to find the cheapest total, scans barcodes, and
recognises products and shelf price tags with the camera. Search relevance is measured in CI, so
that "muz" (banana) finds bananas, not banana wafers.

`Kotlin` `MVVM` `Hilt` `Room` `ML Kit` `Flask`

### [ML Fundamentals](https://github.com/dasdelenbugra/ml-fundamentals)

Three classical projects kept as a record of the basics: a CNN for face-mask detection, KNN with
neighbourhood components analysis for breast cancer classification, and six models compared on
mushroom edibility.

`TensorFlow` `Keras` `scikit-learn`

### [Notzy](https://github.com/dasdelenbugra/Notzy)

An Android notes app that turns photographed handwriting or print into editable text with on-device
text recognition.

`Kotlin` `ML Kit` `Room` `MVVM`

## How I work

- **Measure, then claim.** Casefile publishes every evaluation run with a hand-review note,
  including the mistakes review found in the evaluator itself. Item Counter counts with a detector
  because the language model's counts of the same photo varied from run to run.
- **Give each job to what does it reliably.** Counting goes to a detector, arithmetic to SQL,
  citations to code; the language model reads, plans and explains.
- **Make failures visible.** Casefile underlines numbers no query returned and stamps answers it
  cannot back with evidence. Market Rehberim shows how old a price is instead of promising live
  prices.

## Experience

**Full-stack developer intern.** Added schema.org structured data, a sitemap and robots.txt across
a company's production website, integrated a live-support widget and built a references section,
in a Next.js and TypeScript codebase.

## Tools

- **Models and ML:** Python, LLM tool calling, RAG, evaluation, Ollama, Gemini, YOLO,
  ONNX Runtime, TensorFlow, Keras, scikit-learn, OpenCV, ML Kit
- **Backend:** FastAPI, Flask, SQLite, Docker
- **Web and mobile:** TypeScript, Next.js, React, Kotlin, Android (MVVM, Hilt, Room, Coroutines)
- **Quality:** pytest, Vitest, ruff, mypy, GitHub Actions

## Education and certificates

- B.Sc. Computer Engineering, Tokat Gaziosmanpaşa University, 82.47/100 overall and 94.54/100 in
  the final semester
- Generative AI Tools and Prompt Engineering Workshop, BTK Akademi, 42 hours, 2024
- AI Specialization Program, Fundamentals, Ministry of Industry and Technology of Türkiye, 2024
- Introduction to Machine Learning, AI Business School, 2024
- Android Development Bootcamp, 68 lessons, Pupillica, 2020

Looking for junior AI engineer roles: remote, or in İzmir, Aydın or İstanbul.
