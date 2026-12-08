/* =========================================
   1. MOBILE MENU (the ☰ button)
   ========================================= */
const toggle = document.querySelector('.menu-toggle');
const menu = document.querySelector('.menu');

if (toggle && menu) {
  // When ☰ is clicked: open the menu if closed, close it if open
  toggle.addEventListener('click', function () {
    menu.classList.toggle('open');
  });

  // When any menu link is clicked: close the menu
  menu.querySelectorAll('a').forEach(function (link) {
    link.addEventListener('click', function () {
      menu.classList.remove('open');
    });
  });
}

/* =========================================
   2. ROTATING "I'M A ..." LINE
   Edit the words in the list to change what is typed.
   ========================================= */
const words = [
  'Mechanical Engineering Student',
  'Student Researcher',
  'Renewable Energy Enthusiast',
  'Sustainable Materials Explorer'
];

const typed = document.getElementById('typed');
const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

if (typed && !reduceMotion) {
  let wordIndex = 0;   // which word we are on
  let letters = 0;     // how many letters are showing
  let deleting = false;

  function typeStep() {
    const word = words[wordIndex];
    typed.textContent = word.slice(0, letters);

    if (!deleting && letters < word.length) {
      letters++;                       // type one more letter
      setTimeout(typeStep, 80);
    } else if (!deleting) {
      deleting = true;                 // pause on the full word
      setTimeout(typeStep, 1800);
    } else if (letters > 0) {
      letters--;                       // erase one letter
      setTimeout(typeStep, 40);
    } else {
      deleting = false;                // move to the next word
      wordIndex = (wordIndex + 1) % words.length;
      setTimeout(typeStep, 300);
    }
  }

  typeStep();
}

/* =========================================
   3. PROJECT FILTER BUTTONS
   ========================================= */
const filterButtons = document.querySelectorAll('.filter-btn');
const projectCards = document.querySelectorAll('#projects .card');

filterButtons.forEach(function (button) {
  button.addEventListener('click', function () {
    // highlight the clicked button only
    filterButtons.forEach(function (b) { b.classList.remove('active'); });
    button.classList.add('active');

    // show cards in the chosen category, hide the rest
    const choice = button.dataset.filter;
    projectCards.forEach(function (card) {
      if (choice === 'all' || card.dataset.category === choice) {
        card.style.display = '';
      } else {
        card.style.display = 'none';
      }
    });
  });
});

/* =========================================
   4. FADE-IN WHILE SCROLLING
   ========================================= */
const revealItems = document.querySelectorAll(
  'section h2, #about p, .card, .filters, #skills h3, #skills ul, #education h3, #education ul, #activities ul, #contact p'
);

if ('IntersectionObserver' in window) {
  revealItems.forEach(function (item) { item.classList.add('reveal'); });

  const observer = new IntersectionObserver(function (entries) {
    entries.forEach(function (entry) {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');   // fade it in
        observer.unobserve(entry.target);        // only once
      }
    });
  }, { threshold: 0.12 });

  revealItems.forEach(function (item) { observer.observe(item); });
}
