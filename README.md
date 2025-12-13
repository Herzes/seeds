import React, { useState, useEffect } from "react";
import "./App.css";

function App() {
const [seed, setSeed] = useState(null);

useEffect(() => {
fetch("http://localhost:5000/daily-seed")
.then(res => res.json())
.then(data => setSeed(data));
}, []);

return (
<div className="container">
<header>
<h1>Today's Seed</h1>
</header>

{seed && (
<section className="daily-card">
<h2>"{seed.text}"</h2>
<p className="example">{seed.example}</p>
</section>
)}

<footer>
<nav>
<button>￼ Home</button>
<button>￼ Garden</button>
<button>⋯ More</button>
</nav>
</footer>
</div>
);
}

export default App;