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
          <a href="/photo_6255882774917091874_y.jpg" target="_blank" rel="noopener">
            <img class="profile-pic" src="/photo_6255882774917091874_y.jpg" alt="Me">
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
                <a :href="'/' + item[0]" target="_blank" rel="noopener">
                  <img :src="'/' + item[0]" :alt="item[1]" loading="lazy">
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
import '../assets/mystyle.css'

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
.fruits { max-width: 1150px; margin: 1rem auto 0; }

.fruit-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1rem;
}

.fruit-grid > div { margin: 0; border-radius: 10px; text-align: center; }
</style>