(() => {
  const root = document.documentElement;
  root.classList.add('js');

  const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
  const finePointer = matchMedia('(pointer: fine)').matches && !reduce;
  const $ = (sel, scope = document) => scope.querySelector(sel);
  const $$ = (sel, scope = document) => [...scope.querySelectorAll(sel)];

  /* 1) Ticker: duplicate the group so the loop is seamless */
  const track = $('.ticker-track');
  if (track) track.innerHTML += track.innerHTML;

  /* 2) Split the name into letters for the entrance animation */
  const nameEl = $('#name');
  let letter = 0;
  nameEl.innerHTML = nameEl.textContent.split(' ').map(word =>
    `<span class="word">${[...word].map(ch => `<span class="ch" style="--i:${letter++}">${ch}</span>`).join('')}</span>`
  ).join('');

  /* 3) Typewriter for the role line */
  const roles = [
    'Full-stack web applications',
    'YOLOv8 vision pipelines',
    'LLM document understanding',
    'FastAPI and React products'
  ];
  const typed = $('#typed');
  if (reduce) {
    typed.textContent = roles[0];
  } else {
    let r = 0, c = 0, deleting = false;
    const type = () => {
      const word = roles[r];
      typed.textContent = word.slice(0, c);
      let delay = 75;
      if (!deleting && c < word.length) {
        c++;
      } else if (!deleting) {
        deleting = true;
        delay = 1600;
      } else if (c > 0) {
        c--;
        delay = 35;
      } else {
        deleting = false;
        r = (r + 1) % roles.length;
        delay = 350;
      }
      setTimeout(type, delay);
    };
    type();
  }

  /* 4) Scroll: progress bar, nav state, back-to-top, timeline fill */
  const progress = $('.progress');
  const nav = $('.nav');
  const toTop = $('#to-top');
  const timeline = $('#timeline');
  const onScroll = () => {
    const max = root.scrollHeight - root.clientHeight;
    progress.style.transform = `scaleX(${max > 0 ? window.scrollY / max : 0})`;
    nav.classList.toggle('scrolled', window.scrollY > 40);
    toTop.classList.toggle('show', window.scrollY > 700);
    if (timeline) {
      const rect = timeline.getBoundingClientRect();
      const p = (window.innerHeight * 0.6 - rect.top) / rect.height;
      timeline.style.setProperty('--p', Math.min(1, Math.max(0, p)).toFixed(3));
    }
  };
  window.addEventListener('scroll', onScroll, { passive: true });
  window.addEventListener('resize', onScroll);
  onScroll();

  /* 5) Highlight the nav link for the section in view */
  const links = $$('.nav-links a');
  const navObserver = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (!entry.isIntersecting) return;
      links.forEach(a => a.classList.toggle('active', a.getAttribute('href') === `#${entry.target.id}`));
    });
  }, { rootMargin: '-45% 0px -50% 0px' });
  links.forEach(a => {
    const target = $(a.getAttribute('href'));
    if (target) navObserver.observe(target);
  });

  /* 6) Mobile menu */
  const menuBtn = $('#menu-btn');
  const setMenu = open => {
    nav.classList.toggle('open', open);
    menuBtn.setAttribute('aria-expanded', String(open));
    menuBtn.setAttribute('aria-label', open ? 'Close menu' : 'Open menu');
    menuBtn.innerHTML = `<i class="fa-solid ${open ? 'fa-xmark' : 'fa-bars'}"></i>`;
  };
  menuBtn.addEventListener('click', () => setMenu(!nav.classList.contains('open')));
  links.forEach(a => a.addEventListener('click', () => setMenu(false)));

  /* 7) Scroll reveals */
  const revealObserver = new IntersectionObserver((entries, obs) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('in');
        obs.unobserve(entry.target);
      }
    });
  }, { threshold: 0.15, rootMargin: '0px 0px -40px 0px' });
  $$('.reveal').forEach(el => revealObserver.observe(el));

  /* 8) Count up numbers once visible */
  const countObserver = new IntersectionObserver((entries, obs) => {
    entries.forEach(entry => {
      if (!entry.isIntersecting) return;
      const el = entry.target;
      const to = Number(el.dataset.to);
      if (reduce) {
        el.textContent = to;
      } else {
        const start = performance.now();
        const step = now => {
          const t = Math.min((now - start) / 1200, 1);
          el.textContent = Math.round(to * (1 - Math.pow(1 - t, 3)));
          if (t < 1) requestAnimationFrame(step);
        };
        requestAnimationFrame(step);
      }
      obs.unobserve(el);
    });
  }, { threshold: 0.6 });
  $$('.count').forEach(el => countObserver.observe(el));

  /* 9) Cursor glow (desktop only) */
  if (finePointer) {
    const glow = $('#cursor-glow');
    let x = innerWidth / 2, y = innerHeight / 2, cx = x, cy = y;
    window.addEventListener('pointermove', e => {
      x = e.clientX; y = e.clientY;
      glow.classList.add('on');
    }, { passive: true });
    const loop = () => {
      cx += (x - cx) * 0.12;
      cy += (y - cy) * 0.12;
      glow.style.transform = `translate3d(${cx}px, ${cy}px, 0)`;
      requestAnimationFrame(loop);
    };
    loop();
  }

  /* 10) 3D tilt on hero viewport and featured project (desktop only) */
  if (finePointer) {
    $$('.tilt').forEach(card => {
      card.addEventListener('pointermove', e => {
        const rect = card.getBoundingClientRect();
        const px = (e.clientX - rect.left) / rect.width - 0.5;
        const py = (e.clientY - rect.top) / rect.height - 0.5;
        card.style.setProperty('--rx', `${(-py * 8).toFixed(2)}deg`);
        card.style.setProperty('--ry', `${(px * 10).toFixed(2)}deg`);
      });
      card.addEventListener('pointerleave', () => {
        card.style.setProperty('--rx', '0deg');
        card.style.setProperty('--ry', '0deg');
      });
    });
  }

  /* 11) Pointer-following glow on project cards */
  $$('.spot').forEach(el => {
    el.addEventListener('pointermove', e => {
      const rect = el.getBoundingClientRect();
      el.style.setProperty('--mx', `${e.clientX - rect.left}px`);
      el.style.setProperty('--my', `${e.clientY - rect.top}px`);
    });
  });

  /* 12) Tech filter tabs */
  const tabs = $$('.tab');
  const tiles = $$('.tile');
  tabs.forEach(tab => {
    tab.addEventListener('click', () => {
      tabs.forEach(t => t.setAttribute('aria-selected', String(t === tab)));
      const filter = tab.dataset.filter;
      let shown = 0;
      tiles.forEach(tile => {
        const visible = filter === 'all' || tile.dataset.cat === filter;
        tile.hidden = !visible;
        if (visible) {
          tile.classList.remove('pop');
          void tile.offsetWidth; // restart the animation
          tile.classList.add('pop');
          tile.style.animationDelay = `${shown * 40}ms`;
          shown++;
        }
      });
    });
  });

  /* 13) Copy email with toast feedback */
  const toast = $('#toast');
  let toastTimer;
  const showToast = message => {
    toast.textContent = message;
    toast.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => toast.classList.remove('show'), 2200);
  };
  $('#copy-email').addEventListener('click', async () => {
    try {
      await navigator.clipboard.writeText('mohammadaliaglodiya51@gmail.com');
      showToast('Email copied to clipboard');
    } catch {
      showToast('Copy failed. Select the address instead.');
    }
  });

  /* 14) Live GitHub numbers (placeholders stay if the API is unreachable) */
  fetch('https://api.github.com/users/TheTomCodes', { headers: { Accept: 'application/vnd.github+json' } })
    .then(res => (res.ok ? res.json() : Promise.reject(res.status)))
    .then(data => {
      $('#gh-followers').textContent = data.followers.toLocaleString();
      $('#gh-followers-kpi').textContent = data.followers.toLocaleString();
      $('#gh-repos').textContent = data.public_repos.toLocaleString();
    })
    .catch(() => { /* keep placeholders */ });

  /* 15) Footer year */
  $('#year').textContent = new Date().getFullYear();
})();
