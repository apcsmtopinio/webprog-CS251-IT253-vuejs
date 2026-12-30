<template>
  <div class="frame" id="home">
    <h1 class="site-title">Who is Stephaniejen?</h1>

    <div class="window">
      <header class="chrome">
        <nav class="win-tabs" aria-label="Page sections">
          <a v-for="n in navItems" :key="n.id" :href="'#' + n.id"
             :class="{ active: activeNav === n.id }">{{ n.label }}</a>
        </nav>
        <div class="toolbar">
          <div class="round-btns" aria-hidden="true">
            <span>&larr;</span><span>&rarr;</span><span>&#8635;</span><span>&#8962;</span>
          </div>
          <div class="url-bar">
            <span aria-hidden="true">&#9729;</span>
            <span>{{ inGuestbook ? 'tep.com/guestbook' : 'tep.com' }}</span>
          </div>
        </div>
      </header>

      <main class="layout" ref="infoView" v-show="!inGuestbook">
        <section class="card" id="about">
          <a :href="IMG + 'photo_6255882774917091874_y.jpg'" target="_blank" rel="noopener">
            <img class="profile-pic" :src="IMG + 'photo_6255882774917091874_y.jpg'" alt="Me">
          </a>
          <h2>About Me</h2>
          <p>Hello! My name is <strong>Stephaniejen Mondragon Topinio</strong>.</p>
          <p>I also go by my nickname, <strong>Tep</strong>.</p>
          <p>I’m someone who enjoys learning new things, exploring my creativity, and developing new skills.</p>
        </section>

        <section class="card" id="education">
          <h2>Education / Achievements</h2>
          <div class="table-wrap">
            <table>
              <thead>
                <tr><th>Level</th><th>Strand/Program</th><th>School</th><th>Accomplishment</th></tr>
              </thead>
              <tbody>
                <tr v-for="row in education" :key="row[2]">
                  <td v-for="(cell, i) in row" :key="i">{{ cell }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </section>

        <section class="card" id="experience">
          <h2>IT Experience</h2>
          <p>Through school activities and projects, I have gained basic knowledge of programming.</p>
          <ul>
            <li v-for="skill in skills" :key="skill">{{ skill }}</li>
          </ul>
        </section>

        <section class="card" id="facts">
          <h2>Facts, Hobbies &amp; Interests</h2>
          <ul class="chips">
            <li v-for="hobby in hobbies" :key="hobby">{{ hobby }}</li>
          </ul>
        </section>

        <section class="card" id="goals">
          <h2>Goals in Life / Dream</h2>
          <p>For my short term goal, as a transferee I want to be able to adapt to my new environment and meet new people that will help each other to grow.</p>
          <p>As for my long term goal in life, I want to achieve my dreams and become successful in my own ways. I want to finish my studies, find a stable job, and become financially independent.</p>
          <p>I know that achieving my goals will take time, patience, and hard work, so I want to keep learning and improving myself.</p>
          <p>I know my dream is nothing much like a bigger dream, but I really want to have a peaceful life and live life for myself. I want to reach a point where I can make decisions, enjoy the things I love, and live constantly without worrying about the future. I want to be comfortable and at peace with myself.</p>
        </section>

        <section class="card" id="gallery">
          <h2>Gallery</h2>
          <div class="tabs" role="tablist">
            <button v-for="t in galleryTabs" :key="t.id" type="button" role="tab"
                    :aria-selected="galleryId === t.id" :class="{ active: galleryId === t.id }"
                    @click="galleryId = t.id">{{ t.label }}</button>
          </div>
          <div role="tabpanel">
            <p>{{ gallery.intro }}</p>
            <div class="gallery-grid">
              <figure v-for="item in gallery.items" :key="item[0]">
                <a :href="IMG + item[0]" target="_blank" rel="noopener">
                  <img :src="IMG + item[0]" :alt="item[1]" loading="lazy">
                </a>
                <figcaption>{{ item[2] }}</figcaption>
              </figure>
            </div>
          </div>
        </section>

        <section class="card" id="links">
          <h2 class="visually-hidden">Websites</h2>
          <div class="flash">
            <button v-if="siteIndex < 0" type="button" class="flash-front" @click="siteIndex = 0">
              <span class="flash-title">Websites That Helped Me</span>
              <span class="flash-hint">Click to open</span>
            </button>
            <div v-else class="flash-back" @keydown.left="move(-1)" @keydown.right="move(1)">
              <button type="button" class="flash-close" aria-label="Close" @click="siteIndex = -1">&times;</button>
              <div class="flash-body">
                <button type="button" class="arrow" aria-label="Previous website" @click="move(-1)">&larr;</button>
                <transition name="slide" mode="out-in">
                  <article class="site" :key="siteIndex">
                    <div class="pic">
                      <img v-if="!failed[site.name]" :src="icon(site.url)" :alt="site.name + ' logo'"
                           @error="failed[site.name] = true">
                      <span v-else class="initial">{{ site.name.charAt(0) }}</span>
                    </div>
                    <h3>{{ site.name }}</h3>
                    <p>{{ site.info }}</p>
                    <a class="visit" :href="site.url" target="_blank" rel="noopener">Visit {{ site.name }}</a>
                  </article>
                </transition>
                <button type="button" class="arrow" aria-label="Next website" @click="move(1)">&rarr;</button>
              </div>
              <p class="flash-count" aria-live="polite">{{ siteIndex + 1 }} of {{ sites.length }}</p>
            </div>
          </div>
        </section>
      </main>

      <main class="layout single" v-show="inGuestbook">
        <section class="card" id="guestbook">
          <h2>Comments</h2>
          <div class="guestbook">
            <form novalidate @submit.prevent="submit">
              <div class="field">
                <label for="gb-name">Your name (optional)</label>
                <input id="gb-name" type="text" v-model="form.name" autocomplete="name">
              </div>
              <div class="field">
                <label for="gb-msg">Comment</label>
                <textarea id="gb-msg" rows="4" v-model="form.message"></textarea>
                <p class="error" v-if="error">{{ error }}</p>
              </div>
              <button type="submit" class="btn">Post comment</button>
              <p class="success" v-if="justSent" role="status">Thank you for your comment!</p>
            </form>

            <h3 class="gb-title">All comments ({{ entries.length }})</h3>
            <p v-if="!entries.length">No comments yet</p>
            <ul class="entries">
              <li v-for="en in entries" :key="en.id">
                <strong>{{ en.name }}</strong>
                <span class="meta">{{ en.date }}</span>
                <p>{{ en.message }}</p>
                <button type="button" class="link-btn" @click="remove(en.id)">Delete</button>
              </li>
            </ul>
          </div>
        </section>
      </main>
    </div>

    <footer class="credit">
      <p>&copy; 2026 Stephaniejen M. Topinio &middot; WEBPROG CS251/IT253</p>
    </footer>
  </div>

  <a href="#home" class="to-top" :class="{ show: showTop }" aria-label="Back to top">&uarr;</a>
</template>

<script setup>
import { ref, reactive, computed, nextTick, onMounted, onBeforeUnmount } from 'vue'
const IMG = 'https://raw.githubusercontent.com/apcsmtopinio/webprog-CS251_IT253-html-lessons/feature/1_SMT_customize_my_website/introduction/'

const navItems = ['about', 'education', 'experience', 'facts', 'goals', 'gallery', 'links', 'guestbook']
  .map(id => ({ id, label: id === 'links' ? 'websites' : id }))

const education = [
  ['Junior and Senior High School', 'Science, Technology, Engineering, and Mathematics', 'Taguig Science High School',
    "With honors, Trainee - Mathematics Trainers' Guild (MTG), Section's 2nd Best Research Proposal"],
  ['College', 'Bachelor of Science in Information Technology', 'Technological University of the Philippines',
    "Manila Technician Institute Member, 3rd Sem Dean's Lister"],
  ['College', 'Bachelor of Science in Information Technology', 'Asia Pacific College', 'None yet, just transferred :>']
]

const skills = ['Creating websites using HTML and CSS', 'Programming using C++', 'Learning SQL and databases',
  'Basic networking', 'Basic computer troubleshooting']

const hobbies = ['Learning coding', 'Painting and creative activities', 'Driving and exploring places',
  'Reading fanfictions, fictions, and novels', 'Learning morse code and flag signaling',
  'Spending time with family and friends', 'Playing roblox, mobile legends, genshin and moree',
  'Playing with my dogs', 'Eating']

const galleryTabs = [
  { id: 'pics', label: 'My Pictures', intro: 'Snaps through my lenses.', items: [
    ['dogs.jpg', 'My three dogs', 'My 3 doggies'],
    ['us.jpg', 'My significant other and me', 'Us'],
    ['37ca6036-e85e-46a6-a1cf-2e4c86526566.jpg', 'Me in ROTC uniform', 'ROTC'],
    ['636c1315-5ac6-4dc6-9376-cb2133fab94d.jpg', 'Me with my friends', 'Friends']
  ] },
  { id: 'college', label: 'College', intro: 'Some college memories', items: [
    ['college/aerobics.jpg', 'Aerobics', 'Aerobics'],
    ['college/bday.jpg', 'Bday', 'They treated me with pizza'],
    ['college/botb.jpg', 'Botb', 'Battle of the bands'],
    ['college/christmas.jpg', 'Christmas', 'Christmas party'],
    ['college/drink.jpg', 'Mirror', 'Random mirror pic'],
    ['college/experience.jpg', 'Moa', 'Went to Moa after class'],
    ['college/gals.jpg', 'Gals', 'Girls sa fg'],
    ['college/miming.jpg', 'Swimming', 'Pansol swimming'],
    ['college/quadro.jpg', '4', 'My main friends']
  ] },
  { id: 'books', label: 'Books', intro: 'Physical books I have.', items: [
    ['books/photo_618516582486053938_y.jpg', 'All', 'All books'],
    ['books/photo_6118516582486053939_y.jpg', 'Fav', 'Favs']
  ] },
  { id: 'projects', label: 'Activities', intro: 'Simple coding activities.', items: [
    ['arrange.jpg', 'Screenshot of a simple game', 'Simple game'],
    ['evacuation.jpg', 'Screenshot of the evacuation C++ system', 'Evacuation C++ System'],
    ['pizzaa.jpg', 'Screenshot of the pizza shop program', 'Pizza shop'],
    ['rental.png', 'Screenshot of the rental management system', 'Rental Management System with Database']
  ] }
]
const galleryId = ref('pics')
const gallery = computed(() => galleryTabs.find(t => t.id === galleryId.value))

const sites = [
  { name: 'W3Schools', url: 'https://www.w3schools.com', info: 'Tutorials and examples for HTML, CSS, and JavaScript. I used it to learn tags, selectors, and layout properties.' },
  { name: 'Khan Academy', url: 'https://www.khanacademy.org', info: 'Free online lessons and practice exercises that I used for learning and reviewing topics.' },
  { name: 'Pinterest', url: 'https://www.pinterest.com', info: 'An image board I browsed for inspiration on the colors, layout, and overall look of this website.' },
  { name: 'Claude AI', url: 'https://claude.ai', info: "An AI assistant that helped me write and improve parts of this site's code, including the Vue.js components." },
  { name: 'Vue.js', url: 'https://vuejs.org', info: 'The JavaScript framework behind my gallery and guestbook. I followed its official guide.' }
]
const siteIndex = ref(-1)
const site = computed(() => sites[siteIndex.value])
const failed = reactive({})
const move = step => { siteIndex.value = (siteIndex.value + step + sites.length) % sites.length }
const icon = url => 'https://www.google.com/s2/favicons?sz=128&domain=' + new URL(url).hostname

const infoView = ref(null)
const inGuestbook = ref(false)
const activeNav = ref('')
const showTop = ref(false)

function onScroll() {
  showTop.value = window.scrollY > 300
  let current = inGuestbook.value ? 'guestbook' : ''
  if (!inGuestbook.value) {
    infoView.value.querySelectorAll('section').forEach(s => {
      if (s.getBoundingClientRect().top <= 140) current = s.id
    })
  }
  activeNav.value = current
}

async function route() {
  const hash = window.location.hash.slice(1)
  inGuestbook.value = hash === 'guestbook'
  document.body.classList.toggle('view-guestbook', inGuestbook.value)
  await nextTick()
  if (inGuestbook.value) window.scrollTo(0, 0)
  else if (hash) document.getElementById(hash)?.scrollIntoView()
  onScroll()
}

const STORAGE_KEY = 'tep-guestbook'
const form = ref({ name: '', message: '' })
const error = ref('')
const justSent = ref(false)
const entries = ref([])
try { entries.value = JSON.parse(localStorage.getItem(STORAGE_KEY)) || [] } catch (e) { entries.value = [] }

const save = () => {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(entries.value)) } catch (e) { }
}

const nextAnonymous = () => {
  const numbers = entries.value.map(en => Number(/^Anonymous (\d+)$/.exec(en.name)?.[1] || 0))
  return 'Anonymous ' + (Math.max(0, ...numbers) + 1)
}

function submit() {
  justSent.value = false
  const message = form.value.message.trim()
  error.value = message.length < 5 ? 'Message must be at least 5 characters.' : ''
  if (error.value) return
  entries.value.unshift({
    id: Date.now(),
    name: form.value.name.trim() || nextAnonymous(),
    message,
    date: new Date().toLocaleDateString()
  })
  save()
  form.value = { name: '', message: '' }
  justSent.value = true
}

const remove = id => {
  entries.value = entries.value.filter(en => en.id !== id)
  save()
}

onMounted(() => {
  window.addEventListener('hashchange', route)
  window.addEventListener('scroll', onScroll)
  route()
})

onBeforeUnmount(() => {
  window.removeEventListener('hashchange', route)
  window.removeEventListener('scroll', onScroll)
})
</script>

<style>
:root {
  --bg: #8c74d4;
  --paper: #f7f3ff;
  --line: #8c74d4;
  --purple: #6d3fc0;
  --purple-dark: #35196e;
  --lavender: #f6f0ff;
  --lavender-deep: #e3d4fb;
  --yellow: #ffd84d;
  --ink: #2a2340;
  --muted: #5e5878;
  --white: #ffffff;
  --radius: 14px;
  --shadow: 0 2px 10px rgba(63, 42, 120, 0.12);
}

* { box-sizing: border-box; }

html { scroll-behavior: smooth; scroll-padding-top: 8.5rem; }

body {
  margin: 0;
  font-family: Arial, sans-serif;
  font-size: 1.0625rem;
  line-height: 1.65;
  color: var(--ink);
  padding: 1rem;
  background: var(--bg);
}

h1, h2, h3 { line-height: 1.2; margin: 0 0 0.6rem; }

a { color: var(--purple); }
a:visited { color: var(--purple-dark); }
a:hover { color: var(--purple-dark); }
a:active { color: var(--yellow); }

:focus-visible { outline: 3px solid var(--purple); outline-offset: 3px; }

.frame {
  position: relative;
  max-width: 1150px;
  margin: 0 auto;
  padding: 3.5rem 0.75rem 1.25rem;
  background: var(--paper);
  border-radius: 36px;
}
.frame::before {
  content: "";
  position: absolute;
  top: 0;
  left: 1.5rem;
  width: 48px;
  height: 70px;
  background: var(--yellow);
  clip-path: polygon(0 0, 100% 0, 100% 100%, 50% 78%, 0 100%);
}

.site-title {
  margin: 0 0 1.25rem;
  text-align: center;
  font-size: clamp(1.5rem, 5vw, 2.2rem);
  color: var(--purple);
}

.window {
  border: 2px solid var(--line);
  border-radius: 20px;
  background: var(--lavender);
}

.chrome {
  position: sticky;
  top: 0;
  z-index: 20;
  background: var(--white);
  border-radius: 18px 18px 0 0;
}

.win-tabs {
  display: flex;
  overflow-x: auto;
  padding: 0.75rem 1rem 0;
  background: var(--paper);
  border-radius: 18px 18px 0 0;
  border-bottom: 2px solid var(--line);
}
.win-tabs a {
  flex: 0 0 auto;
  padding: 0.5rem 1.1rem;
  border: 2px solid var(--line);
  border-bottom: none;
  background: var(--white);
  color: var(--purple);
  font-size: 0.95rem;
  text-decoration: none;
}
.win-tabs a:first-child { border-radius: 14px 0 0 0; }
.win-tabs a:last-child { border-radius: 0 14px 0 0; }
.win-tabs a + a { border-left: none; }
.win-tabs a:hover { background: var(--lavender-deep); }
.win-tabs a.active { background: var(--purple); color: var(--white); }

.toolbar {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.8rem 1rem;
  border-bottom: 2px solid var(--line);
}
.round-btns { display: flex; gap: 0.5rem; }
.round-btns span {
  display: grid;
  place-items: center;
  width: 28px;
  height: 28px;
  border: 2px solid #f2b705;
  border-radius: 50%;
  background: var(--yellow);
  color: var(--purple-dark);
  font-size: 0.95rem;
  font-weight: 700;
}
.url-bar {
  flex: 1;
  display: flex;
  justify-content: space-between;
  gap: 0.5rem;
  min-width: 0;
  padding: 0.2rem 1rem;
  border: 2px solid var(--line);
  border-radius: 999px;
  color: var(--purple);
  font-size: 0.9rem;
}
.url-bar span:last-child { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-weight: 700; }

.credit {
  margin-top: 1.25rem;
  text-align: center;
  font-size: 0.85rem;
  color: var(--purple);
}
.credit p { margin: 0.2rem 0; }

.layout {
  display: grid;
  gap: 1.25rem;
  padding: 1.25rem 1rem;
  grid-template-columns: 1fr;
  grid-template-areas:
    "about"
    "education"
    "experience"
    "facts"
    "goals"
    "gallery"
    "links";
}

.card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 1.5rem;
  box-shadow: var(--shadow);
  border-left: 6px solid var(--purple);
  min-width: 0;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 24px rgba(53, 25, 110, 0.2);
}
.card h2 { color: var(--purple-dark); font-size: 1.6rem; }
.card h2::after {
  content: "";
  display: block;
  width: 48px;
  height: 4px;
  margin-top: 0.4rem;
  border-radius: 4px;
  background: var(--yellow);
}

#about      { grid-area: about; background: var(--purple); color: var(--white); border-left-color: var(--yellow); }
#about h2   { color: var(--yellow); }
#about h2::after { background: var(--white); }
#education  { grid-area: education; }
#experience { grid-area: experience; }
#facts    { grid-area: facts; }
#goals      { grid-area: goals; }
#facts { background: #fff8dc; border-left-color: #f2b705; }
#gallery    { grid-area: gallery; }
#links      { grid-area: links; }

.profile-pic {
  display: block;
  width: 170px;
  height: 170px;
  margin: 0 auto 1rem;
  border-radius: 50%;
  object-fit: cover;
  object-position: center 80%;
  border: 4px solid var(--white);
  box-shadow: 0 0 0 5px var(--yellow), 0 6px 16px rgba(0, 0, 0, 0.3);
}

.table-wrap { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; font-size: 0.95rem; }
th, td { padding: 0.65rem 0.8rem; text-align: left; vertical-align: top; border-bottom: 1px solid var(--lavender-deep); }
th { background: var(--yellow); color: var(--ink); }
tbody tr:nth-child(even) { background: var(--lavender); }
tbody tr:hover { background: var(--lavender-deep); }

.card ul { padding-left: 1.2rem; margin: 0.5rem 0 0; }
.card li { margin-bottom: 0.35rem; }

.tabs {
  display: flex;
  gap: 0.5rem;
  border-bottom: 2px solid var(--lavender-deep);
}
.tabs button {
  padding: 0.5rem 1.1rem;
  border: none;
  border-radius: 10px 10px 0 0;
  background: transparent;
  font: inherit;
  font-weight: 600;
  color: var(--muted);
  cursor: pointer;
}
.tabs button:hover { background: var(--lavender); }
.tabs button.active { background: var(--purple); color: var(--white); }

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 0.75rem;
  margin-top: 1rem;
}
.gallery-grid figure { margin: 0; }
.gallery-grid img {
  width: 100%;
  height: 220px;
  object-fit: cover;
  border-radius: 16px;
  box-shadow: var(--shadow);
  display: block;
  transition: transform 0.2s ease;
}
.gallery-grid img:hover { transform: scale(1.03); }
.gallery-grid img:focus-visible { outline: 3px solid var(--purple); outline-offset: 3px; }
.gallery-grid figcaption { font-size: 0.9rem; color: var(--muted); text-align: center; margin-top: 0.3rem; }

.zoomable { cursor: zoom-in; }

.lightbox {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 100;
  background: rgba(20, 12, 45, 0.85);
  align-items: center;
  justify-content: center;
  padding: 1rem;
  cursor: zoom-out;
}
.lightbox.open { display: flex; }
.lightbox img {
  max-width: 100%;
  max-height: 90vh;
  border-radius: 10px;
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.5);
}

.guestbook .field { margin-bottom: 1rem; border: none; padding: 0; }
.guestbook label, .guestbook legend { display: block; font-weight: 600; margin-bottom: 0.3rem; color: var(--purple-dark); }
.guestbook input[type="text"], .guestbook select, .guestbook textarea {
  width: 100%;
  padding: 0.6rem 0.8rem;
  border: 2px solid var(--lavender-deep);
  border-radius: 10px;
  font: inherit;
  background: var(--white);
}
.guestbook .radio { display: inline-block; margin-right: 1rem; font-weight: 400; }
.guestbook .error { color: #b00020; font-size: 0.9rem; margin: 0.3rem 0 0; }
.guestbook .success { color: #1b6e2d; font-weight: 600; }
.btn {
  padding: 0.6rem 1.4rem;
  border: none;
  border-radius: 999px;
  background: var(--purple);
  color: var(--white);
  font: inherit;
  font-weight: 700;
  cursor: pointer;
}
.btn:hover { background: var(--purple-dark); }
.gb-title { margin-top: 1.5rem; }
.gb-title .avg { display: block; font-size: 0.9rem; font-weight: 400; color: var(--muted); }
.entries { list-style: none; padding: 0; margin: 0; }
.entries li { padding: 0.8rem 1rem; margin-bottom: 0.6rem; background: var(--lavender); border-radius: 10px; }
.entries .meta { display: block; font-size: 0.85rem; color: var(--muted); }
.entries p { margin: 0.3rem 0; }
.link-btn { background: none; border: none; color: var(--purple); text-decoration: underline; cursor: pointer; padding: 0; font: inherit; font-size: 0.85rem; }

.to-top {
  position: fixed;
  right: 1.25rem;
  bottom: 1.25rem;
  z-index: 50;
  display: grid;
  place-items: center;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: var(--yellow);
  color: var(--purple-dark);
  border: 3px solid var(--white);
  font-size: 1.4rem;
  text-decoration: none;
  box-shadow: 0 4px 12px rgba(75, 58, 133, 0.4);
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.25s ease, visibility 0.25s ease;
}
.to-top.show { opacity: 1; visibility: visible; }
.to-top:hover { background: var(--white); color: var(--purple-dark); }

@media (min-width: 800px) {
  .frame { padding: 3.5rem 2rem 1.25rem; }
}

@media (min-width: 700px) {
  .layout {
    grid-template-columns: repeat(2, 1fr);
    grid-template-areas:
      "about      education"
      "experience facts"
      "goals      goals"
      "gallery    gallery"
      "links      links";
  }
}

@media (min-width: 1000px) {
  .layout {
    grid-template-columns: repeat(6, 1fr);
    grid-template-areas:
      "about      about      education  education  education  education"
      "experience experience experience facts    facts    facts"
      "goals      goals      goals      goals      goals      goals"
      "gallery    gallery    gallery    gallery    gallery    gallery"
      "links      links      links      links      links      links";
  }
}

@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  .card, .gallery-grid img, .to-top { transition: none; }
  .card:hover { transform: none; }
}

#facts { display: flex; flex-direction: column; text-align: center; }
#facts h2 { text-align: left; }

.card .chips { list-style: none; padding: 0; margin: 0.75rem 0 0; display: flex; flex-wrap: wrap; justify-content: center; gap: 0.7rem; }
.card .chips li { margin: 0; padding: 0.45rem 1rem; border-radius: 999px; background: var(--yellow); color: var(--purple-dark); font-weight: 700; box-shadow: 0 2px 0 #f2b705; }
.card .chips li:nth-child(even) { background: var(--purple); color: var(--yellow); box-shadow: 0 2px 0 var(--purple-dark); }

.layout.single { grid-template-columns: 1fr; grid-template-areas: none; }

.flash-front {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  width: 100%;
  min-height: 260px;
  padding: 2rem 1rem;
  border: none;
  border-radius: var(--radius);
  background: var(--purple);
  color: var(--white);
  font: inherit;
  cursor: pointer;
  box-shadow: 0 6px 0 var(--purple-dark);
  transition: transform 0.2s ease, background 0.2s ease;
}
.flash-front:hover { background: var(--purple-dark); transform: translateY(-3px); }
.flash-title { font-size: clamp(2rem, 7vw, 3.6rem); font-weight: 700; line-height: 1.15; text-align: center; }
.flash-hint { color: var(--yellow); font-size: 1rem; letter-spacing: 0.08em; text-transform: uppercase; }

.flash-back {
  position: relative;
  min-height: 260px;
  padding: 2.75rem 1rem 1rem;
  background: var(--lavender);
  border: 2px solid var(--lavender-deep);
  border-radius: var(--radius);
}
.flash-close {
  position: absolute;
  top: 0.6rem;
  right: 0.8rem;
  width: 34px;
  height: 34px;
  border: none;
  border-radius: 50%;
  background: var(--purple);
  color: var(--yellow);
  font-size: 1.4rem;
  line-height: 1;
  cursor: pointer;
}
.flash-close:hover { background: var(--purple-dark); }
.flash-body { display: flex; align-items: center; justify-content: center; gap: 0.75rem; }
.flash-body .site { flex: 1; max-width: 520px; background: var(--white); }
.arrow {
  flex: 0 0 auto;
  width: 48px;
  height: 48px;
  border: 2px solid #f2b705;
  border-radius: 50%;
  background: var(--yellow);
  color: var(--purple-dark);
  font-size: 1.4rem;
  font-weight: 700;
  cursor: pointer;
}
.arrow:hover { background: var(--white); }
.flash-count { margin: 1rem 0 0; text-align: center; color: var(--muted); font-size: 0.9rem; }

.site { padding: 1.1rem; text-align: center; border-radius: 14px; border-top: 4px solid var(--yellow); }
.site h3 { color: var(--purple-dark); margin-bottom: 0.4rem; }
.site p { margin: 0 0 0.9rem; font-size: 0.95rem; color: var(--muted); }
.site .pic { display: grid; place-items: center; width: 88px; height: 88px; margin: 0 auto 0.7rem; overflow: hidden; border-radius: 18px; background: var(--lavender); box-shadow: var(--shadow); }
.site .pic img { width: 64px; height: 64px; }
.site .initial { font-size: 2.4rem; font-weight: 700; color: var(--purple); }
.site .visit { display: inline-block; padding: 0.45rem 1.1rem; border-radius: 999px; background: var(--purple); color: var(--white); font-weight: 700; text-decoration: none; }
.site .visit:visited { color: var(--white); }
.site .visit:hover { background: var(--purple-dark); color: var(--yellow); }

.slide-enter-active, .slide-leave-active { transition: opacity 0.2s ease, transform 0.2s ease; }
.slide-enter-from { opacity: 0; transform: translateX(20px); }
.slide-leave-to { opacity: 0; transform: translateX(-20px); }

@media (max-width: 520px) {
  .arrow { width: 40px; height: 40px; }
  .flash-body { gap: 0.4rem; }
}

@media (prefers-reduced-motion: reduce) {
  .slide-enter-active, .slide-leave-active, .flash-front { transition: none; }
}

#gallery { background: #fff8dc; color: var(--ink); border-left-color: #f2b705; }
#gallery .tabs { border-bottom-color: #f2b705; }
#gallery .tabs button { color: var(--purple-dark); }
#gallery .tabs button:hover { background: var(--yellow); }
#gallery .tabs button.active { background: var(--purple); color: var(--white); }
#gallery .gallery-grid figcaption { color: var(--purple-dark); font-weight: 700; }

.visually-hidden { position: absolute; width: 1px; height: 1px; margin: -1px; overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; border: 0; }

[hidden] { display: none !important; }
.view-guestbook .to-top { display: none; }

.tabs button { white-space: nowrap; }

@media (max-width: 520px) {
  .tabs {
    flex-wrap: wrap;
    gap: 0.4rem;
    padding-bottom: 0.5rem;
  }
  .tabs button {
    flex: 1 1 auto;
    padding: 0.5rem 0.8rem;
    font-size: 0.95rem;
    border-radius: 10px;
  }
}

.fruits { max-width: 1150px; margin: 1rem auto 0; }

.fruit-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1rem;
}

.fruit-grid > div { margin: 0; border-radius: 10px; text-align: center; }
</style>