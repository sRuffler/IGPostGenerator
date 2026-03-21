<template>
  <div class="preview-wrapper" :style="wrapperStyle">
    <div ref="postCanvas" class="post-canvas" :style="canvasStyle">
      <!-- Background Image -->
      <div class="bg-image" :style="bgImageStyle"></div>

      <!-- Black Overlay -->
      <div v-if="preset === 'newspiece'" class="overlay overlay--newspiece" :style="newspieceOverlayStyle"></div>
      <div v-else-if="preset === 'editorial'" class="overlay overlay--editorial" :style="editorialOverlayStyle"></div>
      <div v-else class="overlay" :style="overlayStyle"></div>

      <!-- Bottom section border (newspiece) -->
      <div
        v-if="preset === 'newspiece' && showBottomBorder"
        class="bottom-border"
        :style="{ top: `${100 - newspieceBottomHeight}%`, background: dominantColor }"
      ></div>

      <!-- Content -->
      <div
        class="post-content"
        :class="{
          'post-content--editorial': preset === 'editorial',
          'post-content--newspiece': preset === 'newspiece'
        }"
        :style="contentAlignStyle"
      >
        <div v-if="preset !== 'editorial' && preset !== 'newspiece'" class="quote-mark" :style="{ color: dominantColor }">" "</div>
        <p class="title-text" :style="titleStyle" v-html="highlightedTitle"></p>
        <p v-if="preset === 'newspiece' && subheaderText" class="subheader-text" :style="subheaderStyle">{{ subheaderText }}</p>
        <div v-if="preset !== 'editorial' && preset !== 'newspiece'" class="author-section">
          <div class="author-line" :style="{ background: dominantColor }"></div>
          <span class="author-name">{{ authorName }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'PostPreview',
  props: {
    designMode: { type: String, default: 'post' },
    backgroundImage: { type: String, default: null },
    imagePositionX: { type: Number, default: 50 },
    imagePositionY: { type: Number, default: 50 },
    imageScale: { type: Number, default: 1 },
    canvasColor: { type: String, default: '#000000' },
    titleText: { type: String, default: '' },
    authorName: { type: String, default: '' },
    highlightText: { type: String, default: '' },
    highlightColor: { type: String, default: '#6366f1' },
    dominantColor: { type: String, default: '#6366f1' },
    overlayOpacity: { type: Number, default: 0.55 },
    fontSize: { type: Number, default: 38 },
    preset: { type: String, default: 'inspiration' },
    textAlign: { type: String, default: 'left' },
    subheaderText: { type: String, default: '' },
    subheaderFontSize: { type: Number, default: 18 },
    newspieceBottomHeight: { type: Number, default: 50 },
    newspieceBottomColor: { type: String, default: '#000000' },
    showBottomBorder: { type: Boolean, default: false },
    verticalCenter: { type: Boolean, default: false },
    inspirationVerticalAlign: { type: String, default: 'center' }
  },
  computed: {
    isReel() {
      return this.designMode === 'reel'
    },
    wrapperStyle() {
      return {
        aspectRatio: this.isReel ? '9 / 16' : '1 / 1',
        maxWidth: this.isReel ? '320px' : '500px'
      }
    },
    canvasStyle() {
      const style = {
        aspectRatio: this.isReel ? '9 / 16' : '1 / 1'
      }
      if (this.backgroundImage) {
        style.background = this.canvasColor
      } else if (this.preset === 'newspiece') {
        const topPct = 100 - this.newspieceBottomHeight
        style.background = `linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%)`
        style.backgroundSize = `100% ${topPct}%`
        style.backgroundRepeat = 'no-repeat'
      } else {
        style.background = `linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%)`
      }
      return style
    },
    bgImageStyle() {
      if (!this.backgroundImage) return { display: 'none' }
      const base = {
        backgroundImage: `url(${this.backgroundImage})`,
        backgroundSize: 'cover',
        backgroundPosition: `${this.imagePositionX}% ${this.imagePositionY}%`,
        transform: `scale(${this.imageScale})`
      }
      if (this.preset === 'newspiece') {
        base.height = `${100 - this.newspieceBottomHeight}%`
        base.bottom = 'auto'
      }
      return base
    },
    overlayStyle() {
      return {
        background: `rgba(0, 0, 0, ${this.overlayOpacity})`
      }
    },
    editorialOverlayStyle() {
      return {
        background: `linear-gradient(to bottom, rgba(0,0,0,0) 0%, rgba(0,0,0,0) 30%, rgba(0,0,0,${this.overlayOpacity * 0.5}) 45%, rgba(0,0,0,${this.overlayOpacity}) 55%, rgba(0,0,0,1) 70%, rgba(0,0,0,1) 100%)`
      }
    },
    newspieceOverlayStyle() {
      const splitPct = 100 - this.newspieceBottomHeight
      const fadeStart = splitPct - 15
      const col = this.newspieceBottomColor
      const r = parseInt(col.slice(1, 3), 16)
      const g = parseInt(col.slice(3, 5), 16)
      const b = parseInt(col.slice(5, 7), 16)
      return {
        top: `${fadeStart}%`,
        background: `linear-gradient(to bottom, transparent 0%, rgba(${r},${g},${b},0.6) 40%, ${col} 65%, ${col} 100%)`
      }
    },
    titleStyle() {
      const style = {
        fontSize: `${this.fontSize * 0.2}cqi`,
        lineHeight: '1.35',
        textAlign: this.textAlign
      }
      if (this.preset === 'newspiece' && this.verticalCenter && !this.subheaderText) {
        style.marginBottom = '0'
      }
      return style
    },
    subheaderStyle() {
      return {
        fontSize: `${this.subheaderFontSize * 0.2}cqi`,
        lineHeight: '1.4',
        textAlign: this.textAlign
      }
    },
    contentAlignStyle() {
      const alignMap = { left: 'flex-start', center: 'center', right: 'flex-end' }
      const style = {
        alignItems: alignMap[this.textAlign] || 'flex-start'
      }
      if (this.preset === 'newspiece') {
        style.top = `${100 - this.newspieceBottomHeight}%`
        style.height = `${this.newspieceBottomHeight}%`
        style.backgroundColor = this.newspieceBottomColor
        if (this.verticalCenter) {
          style.justifyContent = 'center'
          style.paddingTop = '0'
          style.paddingBottom = '0'
        }
      } else if (this.preset === 'inspiration') {
        const vMap = { top: 'flex-start', center: 'center', bottom: 'flex-end' }
        style.justifyContent = vMap[this.inspirationVerticalAlign] || 'center'
      }
      return style
    },
    highlightedTitle() {
      if (!this.highlightText || !this.titleText) return this.escapeHtml(this.titleText)
      const escaped = this.escapeHtml(this.titleText)
      const escapedHighlight = this.escapeHtml(this.highlightText)
      if (!escapedHighlight) return escaped
      try {
        const words = escapedHighlight.split(/\s+/).filter(Boolean)
        const pattern = words.map(w => w.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')).join('|')
        const regex = new RegExp(`(${pattern})`, 'gi')
        return escaped.replace(regex, `<span style="color: ${this.highlightColor}">$1</span>`)
      } catch {
        return escaped
      }
    }
  },
  methods: {
    escapeHtml(text) {
      const div = document.createElement('div')
      div.textContent = text
      return div.innerHTML
    }
  }
}
</script>

<style scoped>
.preview-wrapper {
  width: 100%;
  max-width: 500px;
  transition: all 0.3s ease;
  container-type: inline-size;
}

.post-canvas {
  position: relative;
  width: 100%;
  border-radius: var(--radius-lg);
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
}

.bg-image {
  position: absolute;
  inset: 0;
  z-index: 0;
}

.overlay {
  position: absolute;
  inset: 0;
  z-index: 1;
}

.post-content {
  position: relative;
  z-index: 2;
  display: flex;
  flex-direction: column;
  justify-content: center;
  height: 100%;
  padding: 10%;
}

.post-content--editorial {
  justify-content: flex-end;
  padding-bottom: 10%;
}

.post-content--newspiece {
  justify-content: flex-start;
  padding-top: 5%;
}

.overlay--newspiece {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 1;
}

.bottom-border {
  position: absolute;
  left: 0;
  right: 0;
  height: 4px;
  z-index: 3;
}

.subheader-text {
  font-family: 'Inter', sans-serif;
  color: rgba(255, 255, 255, 0.7);
  font-weight: 400;
  margin-top: -3.2cqi;
  margin-bottom: 3.2cqi;
}

.quote-mark {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: 16cqi;
  font-weight: 800;
  line-height: 0.8;
  margin-bottom: 1.6cqi;
  opacity: 0.9;
  max-height: 8cqi;
}

.title-text {
  font-family: 'Playfair Display', Georgia, serif;
  color: #ffffff;
  font-weight: 700;
  letter-spacing: -0.1cqi;
  margin-bottom: 6.4cqi;
}

.author-section {
  display: flex;
  align-items: flex-start;
  gap: 2.8cqi;
}

.author-line {
  width: 6.4cqi;
  height: 2px;
  border-radius: 2px;
  flex-shrink: 0;
  margin-top: 0.55em;
}

.author-name {
  font-family: 'Inter', sans-serif;
  font-size: 2.8cqi;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.7);
  text-transform: uppercase;
  letter-spacing: 0.4cqi;
  word-break: break-word;
  min-width: 0;
  flex: 1;
}
</style>
