<h1>AI Pitch Deck Evaluation System</h1>

<h2>⚙️ Installation</h2>

<p>Install all required dependencies using:</p>

<pre><code>pip install -r requirements.txt
</code></pre>

<h2>🚀 How to Run the Tool</h2>

<p>To analyze a pitch deck in PDF format:</p>

<pre><code>python main.py path/to/your_pitch_deck.pdf
</code></pre>

<p>Or for a PowerPoint presentation:</p>

<pre><code>python main.py path/to/your_pitch_deck.pptx
</code></pre>

<h2>📄 Output</h2>

<p>After execution, the system automatically generates:</p>

<pre><code>report.pdf
</code></pre>

<p>The generated report includes:</p>

<ul>
    <li>Investor Communication &amp; Deck Clarity Score</li>
    <li>Narrative &amp; Founder Storytelling Score</li>
    <li>Problem–Solution Fit Score</li>
    <li>Strengths</li>
    <li>Weaknesses</li>
    <li>Investor Insights</li>
    <li>Potential Risks</li>
    <li>Final Investment Grade (A–D)</li>
</ul>

<h2>💡 Example</h2>

<pre><code>python main.py demo_deck.pdf
</code></pre>

<p>Expected console output:</p>

<pre><code>DONE → report.pdf generated
</code></pre>

<h2>⚠️ Requirements</h2>

<ul>
    <li>Python 3.9 or higher</li>
    <li>Internet connection (required for Groq API access)</li>
</ul>

