# sections-better-today-lounge.liquid
Lounge page
{% comment %}
  Better Today Lounge – Shopify Online Store 2.0 Section (CLEAN)
  - Compact Spotify single-track embed inside Now Playing
  - Acceptance video uses your YouTube Short
  - Cocktail + Reading blocks supported
{% endcomment %}

{% schema %}
{
  "name": "Better Today Lounge",
  "tag": "section",
  "class": "section bttr-lounge",
  "settings": [
    {"type":"text","id":"eyebrow","label":"Eyebrow tagline","default":"Reflect · Renew · Relax"},
    {"type":"text","id":"title","label":"Title","default":"The Better Today Lounge"},
    {"type":"textarea","id":"subtitle","label":"Intro text","default":"A virtual space to uncoil your shoulders and refill your cup—one song, one story, one sip, one page at a time."},

    { "type": "header", "content": "Song feature" },
    {"type":"text","id":"song_title","label":"Song title","default":"It’s Going To Be Ok"},
    {"type":"text","id":"song_artist","label":"Artist","default":"Drew The Reminder"},
    {"type":"image_picker","id":"song_cover","label":"Song cover"},
    {"type":"textarea","id":"song_desc","label":"Song description","default":"A calm, hopeful groove to settle your breath and lift your spirit."},
    {"type":"text","id":"spotify_track_url","label":"Spotify track URL (single track)","default":""},
    {"type":"url","id":"song_audio","label":"Fallback audio file URL (MP3/WAV)"},

    { "type": "header", "content": "Video feature" },
    {"type":"text","id":"video_title","label":"Video title","default":"Acceptance: the doorway to Better Today"},
    {"type":"text","id":"video_url","label":"YouTube or Vimeo URL","default":"https://youtube.com/shorts/OXZwikfpCMw?si=lvcytexdgGv4_keD"},
    {"type":"textarea","id":"video_desc","label":"Video description","default":"A short talk on welcoming what is, then choosing your next best step."},

    { "type": "header", "content": "Featured cocktail" },
    {"type":"text","id":"cocktail_name","label":"Cocktail name","default":"Golden Calm Spritz"},
    {"type":"image_picker","id":"cocktail_image","label":"Cocktail image"},
    {"type":"textarea","id":"cocktail_blurb","label":"Blurb","default":"Light, bright, and a little citrus—crafted for unhurried evenings."},
    {"type":"text","id":"cocktail_note","label":"Note (e.g., zero-proof option)","default":"Zero-proof by default. Add 1 oz bourbon for a spirited option."},

    { "type": "header", "content": "Design" },
    {"type":"color","id":"accent","label":"Accent color","default":"#f59e0b"},
    {"type":"color","id":"bg_top","label":"Background top","default":"#000000"},
    {"type":"color","id":"bg_bottom","label":"Background bottom","default":"#0a0a0a"}
  ],
  "blocks": [
    {"type":"ingredient","name":"Ingredient","settings":[{"type":"text","id":"text","label":"Ingredient","default":"2 oz ginger tea (chilled)"}]},
    {"type":"step","name":"Step","settings":[{"type":"text","id":"text","label":"Step","default":"Add tea, lemon, and honey syrup to an ice-filled glass"}]},
    {"type":"reading","name":"Reading item","settings":[
      {"type":"text","id":"tag","label":"Tag","default":"Reflection"},
      {"type":"text","id":"title","label":"Title","default":"The S.A.R.A.H. Cycle"},
      {"type":"text","id":"author","label":"Author","default":"Drew The Reminder"},
      {"type":"url","id":"link","label":"Link"}
    ]}
  ],
  "max_blocks": 50,
  "presets": [
    {"name":"Better Today Lounge","category":"Better Today"}
  ]
}
{% endschema %}

<section class="bttr-lounge-section" style="--bttr-accent: {{ section.settings.accent }}; background: linear-gradient(180deg, {{ section.settings.bg_top }}, {{ section.settings.bg_bottom }});">
  <div class="page-width">
    <div class="bttr-hero">
      {% if section.settings.eyebrow != blank %}<p class="bttr-eyebrow">{{ section.settings.eyebrow }}</p>{% endif %}
      <h2 class="bttr-title">{{ section.settings.title }}</h2>
      {% if section.settings.subtitle != blank %}<p class="bttr-subtitle">{{ section.settings.subtitle }}</p>{% endif %}
    </div>

    <div class="bttr-grid">
      <!-- Now Playing -->
      <div class="bttr-card bttr-span-2">
        <div class="bttr-card-header">
          <span class="bttr-eyebrow">Now Playing</span>
          <span class="bttr-meta">{{ section.settings.song_artist }}</span>
        </div>
        <div class="bttr-media">
          {% if section.settings.song_cover %}
            <img class="bttr-cover" src="{{ section.settings.song_cover | image_url: width: 600 }}" alt="{{ section.settings.song_title | escape }} cover" loading="lazy" />
          {% endif %}
          <div class="bttr-media-body">
            <h3 class="bttr-card-title">{{ section.settings.song_title }}</h3>
            {% if section.settings.song_desc != blank %}<p class="bttr-text">{{ section.settings.song_desc }}</p>{% endif %}

            {% assign s_url = section.settings.spotify_track_url %}
            {% if s_url contains 'track/' %}
              {% assign parts = s_url | split: 'track/' %}
              {% assign rest = parts[1] | split: '?' | first %}
              {% assign track_id = rest %}
              <div class="bttr-spotify">
                <iframe style="border-radius:12px" src="https://open.spotify.com/embed/track/{{ track_id }}?utm_source=generator" width="100%" height="152" frameborder="0" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>
              </div>
            {% elsif section.settings.song_audio != blank %}
              <audio class="bttr-audio" controls preload="none" src="{{ section.settings.song_audio }}"></audio>
            {% else %}
              <div class="bttr-placeholder">Add a Spotify track URL or audio URL to enable playback.</div>
            {% endif %}
          </div>
        </div>
      </div>

      <!-- Cocktail -->
      <div class="bttr-card">
        <div class="bttr-card-header">
          <span class="bttr-eyebrow">Featured Cocktail</span>
          {% if section.settings.cocktail_note != blank %}<span class="bttr-chip">{{ section.settings.cocktail_note }}</span>{% endif %}
        </div>
        {% if section.settings.cocktail_image %}
          <img class="bttr-image" src="{{ section.settings.cocktail_image | image_url: width: 900 }}" alt="{{ section.settings.cocktail_name | escape }}" loading="lazy" />
        {% endif %}
        <h3 class="bttr-card-title">{{ section.settings.cocktail_name }}</h3>
        {% if section.settings.cocktail_blurb != blank %}<p class="bttr-text">{{ section.settings.cocktail_blurb }}</p>{% endif %}
        <div class="bttr-columns">
          <div>
            <h4 class="bttr-h4">Ingredients</h4>
            <ul class="bttr-list">
              {% for block in section.blocks %}
                {% if block.type == 'ingredient' %}<li>{{ block.settings.text }}</li>{% endif %}
              {% endfor %}
            </ul>
          </div>
          <div>
            <h4 class="bttr-h4">Steps</h4>
            <ol class="bttr-list bttr-ol">
              {% for block in section.blocks %}
                {% if block.type == 'step' %}<li>{{ block.settings.text }}</li>{% endif %}
              {% endfor %}
            </ol>
          </div>
        </div>
      </div>

      <!-- Video -->
      <div class="bttr-card bttr-span-2">
        <div class="bttr-card-header"><span class="bttr-eyebrow">Video of the Week</span></div>
        {% if section.settings.video_desc != blank %}<p class="bttr-text">{{ section.settings.video_desc }}</p>{% endif %}
        {% assign v = section.settings.video_url %}
        {% if v contains 'youtube.com/shorts/' %}
          {% assign vid = v | split: 'shorts/' | last | split: '?' | first %}
          <div class="bttr-video"><iframe src="https://www.youtube.com/embed/{{ vid }}" title="Video" frameborder="0" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" allowfullscreen></iframe></div>
        {% else %}
          <div class="bttr-placeholder">Add a YouTube or Vimeo URL.</div>
        {% endif %}
      </div>

      <!-- Reading -->
      <div class="bttr-card">
        <div class="bttr-card-header"><span class="bttr-eyebrow">Recommended Reading</span></div>
        <div class="bttr-reading">
          {% for block in section.blocks %}
            {% if block.type == 'reading' %}
              <a class="bttr-reading-item" href="{{ block.settings.link | default: '#' }}">
                <div class="bttr-chip bttr-muted">{{ block.settings.tag }}</div>
                <div class="bttr-reading-title">{{ block.settings.title }}</div>
                <div class="bttr-reading-author">{{ block.settings.author }}</div>
              </a>
            {% endif %}
          {% endfor %}
        </div>
      </div>
    </div>
  </div>
</section>

<style>
  .bttr-lounge-section { color: #e5e7eb; padding: 4rem 0; background: #000; }
  .bttr-lounge .page-width { max-width: 1200px; margin: 0 auto; }
  .bttr-hero { margin-bottom: 2rem; }
  .bttr-eyebrow { text-transform: uppercase; letter-spacing: .25em; font-size: .72rem; color: rgba(255,191,0,.85); }
  .bttr-title { font-size: clamp(2rem,4vw,3rem); font-weight:700; color:#fafafa; }
  .bttr-grid { display:grid; gap:1rem; grid-template-columns:1fr; }
  @media(min-width:768px){.bttr-grid{grid-template-columns:repeat(3,1fr);} .bttr-span-2{grid-column:span 2;}}
  .bttr-card { background:rgba(255,255,255,.05); border:1px solid rgba(255,255,255,.12); border-radius:20px; padding:1.25rem; }
  .bttr-reading-item { display:block; border:1px solid rgba(255,255,255,.1); border-radius:14px; padding:.75rem; background:rgba(255,255,255,.03); text-decoration:none; color:#e5e7eb; }
  .bttr-video { position:relative; aspect-ratio:16/9; border-radius:14px; overflow:hidden; }
  .bttr-video iframe { width:100%; height:100%; }
</style>
