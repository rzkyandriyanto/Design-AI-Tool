<template>
  <section class="gallery" id="gallery">
    <div class="gallery__container">

      <!-- ================= ROW 1: Video Left, Scroll-Reveal Text Right ================= -->
      <div class="gallery__row gallery__row--video-left">
        <!-- Left: Video Frame 1 -->
        <div class="gallery__video-col">
          <div class="video-showcase-frame">
            <video
              class="feature-video-player"
              src="/home-feature-2.mp4"
              autoplay
              loop
              muted
              playsinline
            ></video>
          </div>
        </div>

        <!-- Right: Minimalist Text 1 with ScrollReveal -->
        <div class="gallery__text-col">
          <ScrollReveal
            tag="h2"
            class-name="gallery__title"
            text="Come for the design. Stay for the breakdown."
            :base-opacity="0.2"
            :base-blur="3"
          />

          <ScrollReveal
            tag="p"
            class-name="gallery__desc"
            text="Upload any screenshot, video, or interface to instantly extract color palettes, font pairings, visual hierarchy, and strategic design intent."
            :base-opacity="0.25"
            :base-blur="2"
          />
        </div>
      </div>

      <!-- ================= ROW 2: Scroll-Reveal Text Left, Video Right ================= -->
      <div class="gallery__row gallery__row--video-right">
        <!-- Left: Minimalist Text 2 with ScrollReveal -->
        <div class="gallery__text-col">
          <ScrollReveal
            tag="h2"
            class-name="gallery__title"
            text="See what people are making."
            :base-opacity="0.2"
            :base-blur="3"
          />

          <ScrollReveal
            tag="p"
            class-name="gallery__desc"
            text="Browse projects from designers, developers, studios, and agencies. Filter by discipline, tools, or technology, then connect with the people behind the work."
            :base-opacity="0.25"
            :base-blur="2"
          />
        </div>

        <!-- Right: Video Frame 2 -->
        <div class="gallery__video-col">
          <div class="video-showcase-frame">
            <video
              class="feature-video-player"
              src="/mixkit-a-young-man-with-dreadlocks-is-working-standing-on-a-50601-hd-ready.mp4"
              autoplay
              loop
              muted
              playsinline
            ></video>
          </div>
        </div>
      </div>

      <!-- ================= ROW 3: CIRCULAR GALLERY (Text Top, 3D Circular Animation Bottom) ================= -->
      <div class="gallery__circular-section">
        <!-- Text on Top -->
        <div class="gallery__circular-header">
          <ScrollReveal
            tag="h2"
            class-name="gallery__title gallery__title--center"
            text="Explore the curated design vault."
            :base-opacity="0.2"
            :base-blur="3"
          />

          <ScrollReveal
            tag="p"
            class-name="gallery__desc gallery__desc--center"
            text="Drag to rotate through analyzed interfaces, editorial typography, and visual systems from creators worldwide."
            :base-opacity="0.25"
            :base-blur="2"
          />
        </div>

        <!-- 3D Circular Gallery Animation on Bottom (Full Bleed Viewport Width) -->
        <div class="gallery__circular-body">
          <CircularGallery
            :items="vaultPhotos"
            :card-width="420"
            :card-height="560"
            :bend="1.2"
            :spin-speed="0.16"
          />
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
import ScrollReveal from './ScrollReveal.vue'
import CircularGallery from './CircularGallery.vue'

// Unused photos from public/Photo/ loaded into the 3D Circular Gallery vault
const vaultPhotos = [
  {
    image: '/Photo/34f40a9d-3440-4c67-9719-991645127e24.webp',
    title: 'Minimalist Architecture',
    tag: 'LAYOUT SYSTEM'
  },
  {
    image: '/Photo/6ccb300d-0105-4a6b-8514-1ceee85f5a18.webp',
    title: 'Cyberpunk Interface',
    tag: 'COLOR MOOD'
  },
  {
    image: '/Photo/7fe16c89-86c5-4bcd-a11b-9e62d8832130.webp',
    title: 'Editorial Poster',
    tag: 'TYPOGRAPHY'
  },
  {
    image: '/Photo/8d99e3b5-4d02-4449-8b73-bfe5df6247da.webp',
    title: 'Brutalist Typography',
    tag: 'FONT PAIRING'
  },
  {
    image: '/Photo/aba5697e-5927-4347-81c6-048e828c7686.webp',
    title: '3D Spatial Balance',
    tag: 'OPTICAL FLOW'
  },
  {
    image: '/Photo/b40733ba-0216-4242-920c-5b89f19db6ee.webp',
    title: 'Bauhaus Geometry',
    tag: 'DESIGN STYLE'
  },
  {
    image: '/Photo/b8768cf6-17db-4781-ada2-f88b792e3616.webp',
    title: 'Vibrant Gradients',
    tag: 'PALETTE RATIO'
  },
  {
    image: '/Photo/d0888426-109c-45d8-b81a-fd7c73ba491a.webp',
    title: 'Modern UI Dashboard',
    tag: 'HIERARCHY'
  },
  {
    image: '/Photo/e028aaf9-ea37-4834-ac83-36f34041bba2.webp',
    title: 'Monochrome Editorial',
    tag: 'CONTRAST'
  },
  {
    image: '/Photo/e0edff9d-fd0f-4589-9324-169e079e410f.webp',
    title: 'Avant-Garde Concept',
    tag: 'ART DIRECTION'
  },
  {
    image: '/Photo/e37706b1-77af-4785-b802-2c75ef63aefa.webp',
    title: 'Swiss Grid Specimen',
    tag: 'BASELINE GRID'
  },
  {
    image: '/Photo/e9e168a0-4102-4a95-95cc-a8d9d31c2399.webp',
    title: 'Neo-Brutalist Card',
    tag: 'RAW GEOMETRY'
  },
  {
    image: '/Photo/ea55230d-7c6b-4425-a872-5d5ed07b3290.webp',
    title: 'Retro-Futuristic Poster',
    tag: 'COMPOSITION'
  }
]
</script>

<style scoped>
.gallery {
  background: #0A0A0A;
  padding: 180px 32px 220px;
  position: relative;
  overflow: hidden;
}

.gallery__container {
  max-width: 1240px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 220px;
  position: relative;
}

/* Row Structure */
.gallery__row {
  display: grid;
  grid-template-columns: 1.15fr 1fr;
  gap: 96px;
  align-items: center;
}

.gallery__row--video-right {
  grid-template-columns: 1fr 1.15fr;
}

/* Video Column */
.gallery__video-col {
  position: relative;
  width: 100%;
}

.video-showcase-frame {
  position: relative;
  width: 100%;
  border-radius: 24px;
  overflow: hidden;
  background: #111114;
  box-shadow:
    0 24px 60px rgba(0, 0, 0, 0.6),
    0 4px 16px rgba(0, 0, 0, 0.4);
  transition: transform 0.4s ease, box-shadow 0.4s ease;
}

.video-showcase-frame:hover {
  transform: translateY(-4px);
  box-shadow: 0 35px 80px rgba(0, 0, 0, 0.75);
}

.feature-video-player {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
  border-radius: 24px;
}

/* Minimal Text Column */
.gallery__text-col {
  position: relative;
  text-align: left;
  max-width: 480px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

:deep(.gallery__title) {
  font-family: var(--font-lato);
  font-size: clamp(38px, 4.4vw, 56px);
  font-weight: 700;
  color: #FFFFFF;
  line-height: 1.12;
  letter-spacing: -0.02em;
  display: block;
}

:deep(.gallery__desc) {
  font-family: var(--font-montserrat);
  font-size: 16.5px;
  font-weight: 400;
  line-height: 1.68;
  color: rgba(255, 255, 255, 0.65);
  letter-spacing: -0.01em;
  display: block;
}

/* ================= CIRCULAR GALLERY SECTION ================= */
.gallery__circular-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 70px;
  width: 100vw;
  margin-left: calc(-50vw + 50%);
  position: relative;
  overflow: hidden;
}

.gallery__circular-header {
  text-align: center;
  max-width: 680px;
  padding: 0 24px;
  display: flex;
  flex-direction: column;
  gap: 18px;
  align-items: center;
}

:deep(.gallery__title--center) {
  text-align: center;
}

:deep(.gallery__desc--center) {
  text-align: center;
}

.gallery__circular-body {
  width: 100%;
  position: relative;
}

/* Responsive */
@media (max-width: 1024px) {
  .gallery__container {
    gap: 130px;
  }
  .gallery__row,
  .gallery__row--video-right {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  .gallery__text-col {
    max-width: 100%;
  }
}

@media (max-width: 640px) {
  .gallery {
    padding: 90px 20px 100px;
  }
  .gallery__container {
    gap: 100px;
  }
  :deep(.gallery__title) {
    font-size: 32px;
  }
  :deep(.gallery__desc) {
    font-size: 15px;
  }
  .video-showcase-frame {
    border-radius: 18px;
  }
  .feature-video-player {
    border-radius: 18px;
  }
}
</style>
