:root {
  --purple-100: hsl(254, 88%, 90%);
  --purple-500: hsl(256, 67%, 59%);
  --yellow-100: hsl(31, 66%, 93%);
  --yellow-500: hsl(39, 100%, 71%);
  --white: hsl(0, 0%, 100%);
  --black: hsl(0, 0%, 7%);
  
  --font-body: 'DM Sans', sans-serif;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: var(--font-body);
  font-size: 18px;
  background-color: #f5f5f5; 
  color: var(--black);
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 2rem 1rem;
}

img {
  max-width: 100%;
  display: block;
}

/* --- Typography Utilities --- */
h1 { font-size: 2.5rem; font-weight: 500; line-height: 1.1; letter-spacing: -1px; }
h2 { font-size: 1.75rem; font-weight: 500; line-height: 1.1; letter-spacing: -1px; }
p { font-size: 1rem; font-weight: 400; line-height: 1.4; }
.italic { font-style: italic; }

/* --- Color Utilities --- */
.bg-purple-100 { background-color: var(--purple-100); }
.bg-purple-500 { background-color: var(--purple-500); }
.bg-yellow-100 { background-color: var(--yellow-100); }
.bg-yellow-500 { background-color: var(--yellow-500); }
.bg-white { background-color: var(--white); }
.text-white { color: var(--white); }
.text-purple-500 { color: var(--purple-500); }

/* --- Base Card Styling --- */
.card {
  border-radius: 1rem;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  overflow: hidden;
}

/* =========================================
   DESKTOP LAYOUT (DEFAULT)
========================================= */
.bento-grid {
  display: grid;
  max-width: 1100px;
  width: 100%;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: auto auto auto;
  gap: 1.5rem;
}

/* Grid Area Assignments */
.create-post { 
  grid-area: 1 / 1 / 3 / 2; 
  padding: 2.5rem 2rem; 
  justify-content: center;
}

.social-faster { 
  grid-area: 1 / 2 / 2 / 4; 
  align-items: center;
  text-align: center;
  padding: 2.5rem 1.5rem;
  justify-content: center; 
}
.social-faster .reviews {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  margin-top: 1rem;
}
.social-faster img {
  width: 180px;
}

.schedule-social { 
  grid-area: 1 / 4 / 3 / 5; 
  padding: 2rem 1.5rem; 
}
.schedule-social p { 
  font-size: 0.9rem; 
  margin-top: auto;
}

.manage-multiple { 
  grid-area: 2 / 2 / 3 / 3; 
}

.maintain-schedule { 
  grid-area: 2 / 3 / 3 / 4; 
}
.maintain-schedule img { 
  transform: translateY(1.5rem); 
  width: 120%; 
  max-width: 120%; 
}

.write-ai { 
  grid-area: 3 / 1 / 4 / 2; 
  justify-content: space-between;
}

.audience-growth { 
  grid-area: 3 / 2 / 4 / 3; 
}
.audience-growth h1 {
  font-size: 3rem;
}

.grow-followers { 
  grid-area: 3 / 3 / 4 / 5; 
  flex-direction: row; 
  align-items: center;
  text-align: left; 
  padding: 1.5rem 2rem;
}
.grow-followers img { 
  width: 50%; 
}

/* =========================================
   MOBILE LAYOUT
========================================= */
@media (max-width: 1023px) {
  .bento-grid {
    display: flex;
    flex-direction: column;
    max-width: 375px;
    gap: 1.5rem;
  }

  /* Resetting desktop-specific overrides for mobile */
  .grow-followers {
    flex-direction: column;
    text-align: center;
    padding: 1.5rem;
  }
  
  .grow-followers img {
    width: 100%;
  }

  .maintain-schedule img {
    transform: none;
    width: 100%;
  }
  
  .create-post, .schedule-social {
    padding: 1.5rem;
  }
}