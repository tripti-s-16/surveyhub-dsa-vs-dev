# SurveyHub: DSA vs Development

**Live Website:** https://tripti-s-16.github.io/surveyhub-dsa-vs-dev/

An anonymous survey website built to understand what CSE students really think about DSA, development, AI in projects, and placements.

**Total Responses Collected: 61**

![Website Screenshot](website.png)

## About The Project

Many CSE students are confused about whether to focus more on DSA or development for placements. I built SurveyHub to collect honest, anonymous opinions from students instead of guessing.

The website has 6 questions. Responses are saved automatically in Google Sheets using Google Apps Script.

## Tech Used

- HTML
- CSS
- JavaScript
- Google Apps Script
- Google Sheets
- GitHub Pages for hosting

## Survey Results

### Q1. What matters more for placements?

![Q1 Chart](chart_q1.png)

42.6% students said both DSA and development matter equally. Only 16.4% chose DSA alone and 21.3% chose development alone. 19.7% are still not sure.

### Q2. How much time do you give to DSA daily?

![Q2 Chart](chart_q2.png)

42.6% practice DSA for less than 30 minutes daily. Only 13.1% practice for more than 1 hour. This shows most students know DSA is important, but daily practice is very low.

### Q3. How much help did you take from AI in your project?

![Q3 Chart](chart_q3.png)

Only 14.8% built their project completely on their own. 75.4% used AI in some form. 21.3% honestly admitted that AI wrote most of the code and they just copied it.

### Q4. What stops you from being regular?

![Q4 Chart](chart_q4.png)

The biggest problem is losing motivation after a few days, selected by 37.7% students. Only 9.8% said they are consistent. College workload is not the main reason.

### Q5. If you could choose only one by final year, what would you choose?

![Q5 Chart](chart_q5.png)

This was the closest result. 50.8% chose 500 DSA problems solved and 49.2% chose 3 strong deployed projects. Students are almost exactly divided.

### Q6. What is your biggest fear regarding placements?

![Q6 Chart](chart_q6.png)

The biggest fear is having no good projects on the resume at 32.8%, followed by communication and HR round at 26.2%. Fear of DSA round is lowest at 19.7%.

## Key Insights

1. Students believe both DSA and development matter, but when forced to choose one, they split almost 50-50.
2. DSA practice time is low. 57.4% students practice less than 30 minutes daily or do not practice regularly.
3. AI is now a normal part of project building, but copying AI code without understanding is a serious concern.
4. Lack of consistency and motivation is a bigger problem than college workload.
5. Students fear weak projects and communication rounds more than DSA interviews.

## Conclusion

This survey shows that the DSA vs Development debate has no single winner. Both are important for placements. The real problem found in this survey is not choosing one path, it is staying consistent, practicing regularly, and building projects honestly with understanding instead of only copying AI code.

## How It Works

1. Student opens the live website and answers 6 questions.
2. On submit, JavaScript sends the response to Google Apps Script.
3. Apps Script saves the response in Google Sheets with a timestamp.
4. Results were analysed and converted into charts for this README.
