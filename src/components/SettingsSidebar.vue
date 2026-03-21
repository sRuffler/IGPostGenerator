<template>
  <aside class="sidebar">
    <div class="sidebar-header">
      <h2>Settings</h2>
    </div>

    <div class="sidebar-content">
      <!-- Design Mode -->
      <div class="control-group">
        <label class="control-label">Design Mode</label>
        <div class="mode-selector">
          <button
            class="mode-btn"
            :class="{ active: designMode === 'post' }"
            @click="$emit('update:designMode', 'post')"
          >
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="18" height="18" rx="2"/></svg>
            Post
          </button>
          <button
            class="mode-btn"
            :class="{ active: designMode === 'reel' }"
            @click="$emit('update:designMode', 'reel')"
          >
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="6" y="2" width="12" height="20" rx="2"/></svg>
            Reel
          </button>
        </div>
        <p class="control-hint">{{ designMode === 'reel' ? '1080 × 1920 (9:16)' : '1080 × 1080 (1:1)' }}</p>
      </div>

      <!-- Layout Preset -->
      <div class="control-group">
        <label class="control-label">Layout Preset</label>
        <div class="preset-selector">
          <button
            class="preset-card"
            :class="{ active: preset === 'inspiration' }"
            @click="$emit('update:preset', 'inspiration')"
          >
            <div class="preset-thumb preset-thumb--inspiration">
              <div class="pt-overlay"></div>
              <div class="pt-lines">
                <div class="pt-line pt-line--short"></div>
                <div class="pt-line"></div>
                <div class="pt-line pt-line--med"></div>
              </div>
            </div>
            <span>Inspiration</span>
          </button>
          <button
            class="preset-card"
            :class="{ active: preset === 'editorial' }"
            @click="$emit('update:preset', 'editorial')"
          >
            <div class="preset-thumb preset-thumb--editorial">
              <div class="pt-gradient"></div>
              <div class="pt-lines pt-lines--bottom">
                <div class="pt-line pt-line--short"></div>
                <div class="pt-line"></div>
                <div class="pt-line pt-line--med"></div>
              </div>
            </div>
            <span>Editorial</span>
          </button>
          <button
            class="preset-card"
            :class="{ active: preset === 'newspiece' }"
            @click="$emit('update:preset', 'newspiece')"
          >
            <div class="preset-thumb preset-thumb--newspiece">
              <div class="pt-image-half"></div>
              <div class="pt-black-half">
                <div class="pt-line pt-line--short"></div>
                <div class="pt-line"></div>
                <div class="pt-line pt-line--med"></div>
                <div class="pt-line pt-line--sub"></div>
              </div>
            </div>
            <span>Newspiece</span>
          </button>
        </div>
      </div>

      <!-- ============ IMAGE ACCORDION ============ -->
      <div class="accordion" :class="{ open: openSections.image }">
        <button class="accordion-header" @click="toggleSection('image')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>
          Image
          <svg class="accordion-chevron" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
        </button>
        <div class="accordion-body">
          <!-- Background Image Upload -->
          <div class="control-group">
            <label class="control-label">Background Image</label>
            <div
              class="upload-zone"
              :class="{ 'has-image': backgroundImage }"
              @click="triggerUpload"
              @dragover.prevent
              @drop.prevent="handleDrop"
            >
              <input
                ref="fileInput"
                type="file"
                accept="image/*"
                style="display: none"
                @change="handleFileChange"
              />
              <div v-if="!backgroundImage" class="upload-placeholder">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                  <rect x="3" y="3" width="18" height="18" rx="2" ry="2"/>
                  <circle cx="8.5" cy="8.5" r="1.5"/>
                  <polyline points="21 15 16 10 5 21"/>
                </svg>
                <span>Click or drop image</span>
              </div>
              <div v-else class="upload-preview">
                <img :src="backgroundImage" alt="Background" />
                <button class="remove-btn" @click.stop="removeImage">✕</button>
              </div>
            </div>
          </div>

          <!-- Image Position -->
          <div v-if="backgroundImage" class="control-group">
            <label class="control-label">
              Position
              <button class="reset-pos-btn" @click="resetPosition">Reset</button>
            </label>
            <div class="pos-sliders">
              <div class="pos-slider-row">
                <span class="pos-label">X</span>
                <input
                  type="range"
                  min="0"
                  max="100"
                  step="1"
                  :value="imagePositionX"
                  @input="$emit('update:imagePositionX', Number($event.target.value))"
                  class="slider"
                />
                <span class="pos-value">{{ imagePositionX }}%</span>
              </div>
              <div class="pos-slider-row">
                <span class="pos-label">Y</span>
                <input
                  type="range"
                  min="0"
                  max="100"
                  step="1"
                  :value="imagePositionY"
                  @input="$emit('update:imagePositionY', Number($event.target.value))"
                  class="slider"
                />
                <span class="pos-value">{{ imagePositionY }}%</span>
              </div>
            </div>
          </div>

          <!-- Image Scale -->
          <div v-if="backgroundImage" class="control-group">
            <label class="control-label">
              Scale
              <span class="label-value">{{ Math.round(imageScale * 100) }}%</span>
            </label>
            <input
              type="range"
              class="range-input"
              min="0.2"
              max="3"
              step="0.01"
              :value="imageScale"
              @input="$emit('update:imageScale', parseFloat($event.target.value))"
            />
          </div>

          <!-- Overlay Opacity -->
          <div class="control-group">
            <label class="control-label">
              Overlay Opacity
              <span class="label-value">{{ Math.round(overlayOpacity * 100) }}%</span>
            </label>
            <input
              type="range"
              class="range-input"
              min="0"
              max="1"
              step="0.01"
              :value="overlayOpacity"
              @input="$emit('update:overlayOpacity', parseFloat($event.target.value))"
            />
          </div>

          <!-- Canvas Background Colour -->
          <div class="control-group">
            <label class="control-label">Canvas Colour</label>
            <div class="color-input-row">
              <input
                type="color"
                class="color-picker"
                :value="canvasColor"
                @input="$emit('update:canvasColor', $event.target.value)"
              />
              <input
                type="text"
                class="text-input color-hex"
                :value="canvasColor"
                @input="$emit('update:canvasColor', $event.target.value)"
              />
            </div>
          </div>
        </div>
      </div>

      <!-- ============ TEXT ACCORDION ============ -->
      <div class="accordion" :class="{ open: openSections.text }">
        <button class="accordion-header" @click="toggleSection('text')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 7V4h16v3"/><line x1="12" y1="4" x2="12" y2="20"/><line x1="8" y1="20" x2="16" y2="20"/></svg>
          Text
          <svg class="accordion-chevron" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
        </button>
        <div class="accordion-body">
          <!-- Quote Text -->
          <div class="control-group">
            <label class="control-label">Quote Text</label>
            <textarea
              class="text-input"
              :value="titleText"
              @input="$emit('update:titleText', $event.target.value)"
              rows="3"
              placeholder="Enter your quote..."
            ></textarea>
          </div>

          <!-- Author Name -->
          <div v-if="preset === 'inspiration'" class="control-group">
            <label class="control-label">Author Name</label>
            <input
              type="text"
              class="text-input"
              :value="authorName"
              @input="$emit('update:authorName', $event.target.value)"
              placeholder="Author name"
            />
          </div>

          <!-- Highlight Text -->
          <div class="control-group">
            <label class="control-label">Highlight Text</label>
            <p class="control-hint">Text to highlight in the quote</p>
            <input
              type="text"
              class="text-input"
              :value="highlightText"
              @input="$emit('update:highlightText', $event.target.value)"
              placeholder="Words to highlight..."
            />
          </div>

          <!-- Font Size -->
          <div class="control-group">
            <label class="control-label">
              Font Size
              <span class="label-value">{{ fontSize }}px</span>
            </label>
            <input
              type="range"
              class="range-input"
              min="16"
              max="72"
              step="1"
              :value="fontSize"
              @input="$emit('update:fontSize', parseInt($event.target.value))"
            />
          </div>

          <!-- Subheader Text (Newspiece only) -->
          <div v-if="preset === 'newspiece'" class="control-group">
            <label class="control-label">Subheader Text</label>
            <input
              type="text"
              class="text-input"
              :value="subheaderText"
              @input="$emit('update:subheaderText', $event.target.value)"
              placeholder="Subheader text..."
            />
          </div>

          <!-- Subheader Font Size (Newspiece only) -->
          <div v-if="preset === 'newspiece'" class="control-group">
            <label class="control-label">
              Subheader Size
              <span class="label-value">{{ subheaderFontSize }}px</span>
            </label>
            <input
              type="range"
              class="range-input"
              min="10"
              max="36"
              step="1"
              :value="subheaderFontSize"
              @input="$emit('update:subheaderFontSize', parseInt($event.target.value))"
            />
          </div>

          <!-- Text Alignment -->
          <div class="control-group">
            <label class="control-label">Alignment</label>
            <div class="align-selector">
              <button
                class="align-btn"
                :class="{ active: textAlign === 'left' }"
                @click="$emit('update:textAlign', 'left')"
                title="Left"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="15" y2="12"/><line x1="3" y1="18" x2="18" y2="18"/></svg>
              </button>
              <button
                class="align-btn"
                :class="{ active: textAlign === 'center' }"
                @click="$emit('update:textAlign', 'center')"
                title="Centre"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="3" y1="6" x2="21" y2="6"/><line x1="6" y1="12" x2="18" y2="12"/><line x1="4" y1="18" x2="20" y2="18"/></svg>
              </button>
              <button
                class="align-btn"
                :class="{ active: textAlign === 'right' }"
                @click="$emit('update:textAlign', 'right')"
                title="Right"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="3" y1="6" x2="21" y2="6"/><line x1="9" y1="12" x2="21" y2="12"/><line x1="6" y1="18" x2="21" y2="18"/></svg>
              </button>
            </div>
          </div>

          <!-- Vertical Alignment (Inspiration only) -->
          <div v-if="preset === 'inspiration'" class="control-group">
            <label class="control-label">Vertical Position</label>
            <div class="align-selector">
              <button
                class="align-btn"
                :class="{ active: inspirationVerticalAlign === 'top' }"
                @click="$emit('update:inspirationVerticalAlign', 'top')"
                title="Top"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="4" y1="4" x2="20" y2="4"/><line x1="12" y1="8" x2="12" y2="20"/><polyline points="8 12 12 8 16 12"/></svg>
              </button>
              <button
                class="align-btn"
                :class="{ active: inspirationVerticalAlign === 'center' }"
                @click="$emit('update:inspirationVerticalAlign', 'center')"
                title="Centre"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="4" y1="12" x2="8" y2="12"/><line x1="16" y1="12" x2="20" y2="12"/><rect x="9" y="6" width="6" height="12" rx="1"/></svg>
              </button>
              <button
                class="align-btn"
                :class="{ active: inspirationVerticalAlign === 'bottom' }"
                @click="$emit('update:inspirationVerticalAlign', 'bottom')"
                title="Bottom"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="4" y1="20" x2="20" y2="20"/><line x1="12" y1="4" x2="12" y2="16"/><polyline points="8 12 12 16 16 12"/></svg>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- ============ COLOURS ACCORDION ============ -->
      <div class="accordion" :class="{ open: openSections.colours }">
        <button class="accordion-header" @click="toggleSection('colours')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M12 2a10 10 0 0 1 0 20 7 7 0 0 1 0-14 3.5 3.5 0 0 0 0-6"/></svg>
          Colours
          <svg class="accordion-chevron" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
        </button>
        <div class="accordion-body">
          <!-- Highlight Colour -->
          <div class="control-group">
            <label class="control-label">Highlight Colour</label>
            <div class="color-input-row">
              <input
                type="color"
                class="color-picker"
                :value="highlightColor"
                @input="$emit('update:highlightColor', $event.target.value)"
              />
              <input
                type="text"
                class="text-input color-hex"
                :value="highlightColor"
                @input="$emit('update:highlightColor', $event.target.value)"
              />
            </div>
          </div>

          <!-- Dominant Color -->
          <div class="control-group">
            <label class="control-label">Dominant Colour</label>
            <p class="control-hint">Accent colour for decorative elements</p>
            <div class="color-presets">
              <button
                v-for="color in presetColors"
                :key="color"
                class="preset-swatch"
                :class="{ active: dominantColor === color }"
                :style="{ background: color }"
                @click="$emit('update:dominantColor', color)"
              ></button>
            </div>
            <div class="color-input-row" style="margin-top: 10px">
              <input
                type="color"
                class="color-picker"
                :value="dominantColor"
                @input="$emit('update:dominantColor', $event.target.value)"
              />
              <input
                type="text"
                class="text-input color-hex"
                :value="dominantColor"
                @input="$emit('update:dominantColor', $event.target.value)"
              />
            </div>
          </div>
        </div>
      </div>

      <!-- ============ NEWSPIECE ACCORDION ============ -->
      <div v-if="preset === 'newspiece'" class="accordion" :class="{ open: openSections.newspiece }">
        <button class="accordion-header" @click="toggleSection('newspiece')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 22h16a2 2 0 0 0 2-2V4a2 2 0 0 0-2-2H8a2 2 0 0 0-2 2v16a2 2 0 0 1-2 2Zm0 0a2 2 0 0 1-2-2v-9c0-1.1.9-2 2-2h2"/><path d="M18 14h-8"/><path d="M15 18h-5"/><path d="M10 6h8v4h-8V6Z"/></svg>
          Newspiece
          <svg class="accordion-chevron" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
        </button>
        <div class="accordion-body">
          <!-- Bottom Section Height -->
          <div class="control-group">
            <label class="control-label">
              Bottom Height
              <span class="label-value">{{ newspieceBottomHeight }}%</span>
            </label>
            <div class="height-presets">
              <button
                v-for="h in [40, 50, 60, 70]"
                :key="h"
                class="height-preset-btn"
                :class="{ active: newspieceBottomHeight === h }"
                @click="$emit('update:newspieceBottomHeight', h)"
              >{{ h }}%</button>
            </div>
            <input
              type="range"
              class="range-input"
              min="30"
              max="80"
              step="1"
              :value="newspieceBottomHeight"
              @input="$emit('update:newspieceBottomHeight', parseInt($event.target.value))"
            />
          </div>

          <!-- Bottom Section Colour -->
          <div class="control-group">
            <label class="control-label">Bottom Colour</label>
            <div class="color-input-row">
              <input
                type="color"
                class="color-picker"
                :value="newspieceBottomColor"
                @input="$emit('update:newspieceBottomColor', $event.target.value)"
              />
              <input
                type="text"
                class="text-input color-hex"
                :value="newspieceBottomColor"
                @input="$emit('update:newspieceBottomColor', $event.target.value)"
              />
            </div>
          </div>

          <!-- Section Border -->
          <div class="control-group">
            <label class="control-label toggle-label">
              Section Border
              <button
                class="toggle-switch"
                :class="{ active: showBottomBorder }"
                @click="$emit('update:showBottomBorder', !showBottomBorder)"
              >
                <span class="toggle-knob"></span>
              </button>
            </label>
          </div>

          <!-- Vertical Centre -->
          <div class="control-group">
            <label class="control-label toggle-label">
              Vertical Centre
              <button
                class="toggle-switch"
                :class="{ active: verticalCenter }"
                @click="$emit('update:verticalCenter', !verticalCenter)"
              >
                <span class="toggle-knob"></span>
              </button>
            </label>
          </div>
        </div>
      </div>
    </div>
  </aside>
</template>

<script>
export default {
  name: 'SettingsSidebar',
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
  emits: [
    'update:designMode',
    'update:backgroundImage',
    'update:imagePositionX',
    'update:imagePositionY',
    'update:imageScale',
    'update:canvasColor',
    'update:titleText',
    'update:authorName',
    'update:highlightText',
    'update:highlightColor',
    'update:dominantColor',
    'update:overlayOpacity',
    'update:fontSize',
    'update:preset',
    'update:textAlign',
    'update:subheaderText',
    'update:subheaderFontSize',
    'update:newspieceBottomHeight',
    'update:newspieceBottomColor',
    'update:showBottomBorder',
    'update:verticalCenter',
    'update:inspirationVerticalAlign'
  ],
  data() {
    return {
      openSections: {
        image: true,
        text: false,
        colours: false,
        newspiece: false
      },
      presetColors: [
        '#6366f1', '#8b5cf6', '#ec4899', '#ef4444',
        '#f97316', '#eab308', '#22c55e', '#06b6d4',
        '#3b82f6', '#ffffff'
      ]
    }
  },
  methods: {
    toggleSection(key) {
      this.openSections[key] = !this.openSections[key]
    },
    triggerUpload() {
      this.$refs.fileInput.click()
    },
    handleFileChange(e) {
      const file = e.target.files[0]
      if (file) this.processFile(file)
    },
    handleDrop(e) {
      const file = e.dataTransfer.files[0]
      if (file && file.type.startsWith('image/')) {
        this.processFile(file)
      }
    },
    processFile(file) {
      const reader = new FileReader()
      reader.onload = (e) => {
        this.$emit('update:backgroundImage', e.target.result)
      }
      reader.readAsDataURL(file)
    },
    removeImage() {
      this.$emit('update:backgroundImage', null)
      this.$emit('update:imagePositionX', 50)
      this.$emit('update:imagePositionY', 50)
      this.$emit('update:imageScale', 1)
      if (this.$refs.fileInput) {
        this.$refs.fileInput.value = ''
      }
    },
    resetPosition() {
      this.$emit('update:imagePositionX', 50)
      this.$emit('update:imagePositionY', 50)
      this.$emit('update:imageScale', 1)
    }
  }
}
</script>

<style scoped>
.sidebar {
  width: 380px;
  min-width: 380px;
  background: var(--bg-secondary);
  border-left: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  height: 100vh;
  position: sticky;
  top: 0;
  overflow: hidden;
}

.sidebar-header {
  padding: 24px 24px 0;
  flex-shrink: 0;
}

.sidebar-header h2 {
  font-size: 16px;
  font-weight: 600;
  color: var(--text-primary);
  letter-spacing: -0.3px;
}

.sidebar-content {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  padding: 20px 24px 32px;
  display: flex;
  flex-direction: column;
  gap: 22px;
}

.sidebar-content::-webkit-scrollbar {
  width: 4px;
}

.sidebar-content::-webkit-scrollbar-track {
  background: transparent;
}

.sidebar-content::-webkit-scrollbar-thumb {
  background: var(--bg-tertiary);
  border-radius: 4px;
}

/* Accordion */
.accordion {
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  flex-shrink: 0;
}

.accordion-header {
  display: flex;
  align-items: center;
  gap: 10px;
  width: 100%;
  padding: 14px 16px;
  background: var(--bg-tertiary);
  border: none;
  border-radius: var(--radius-md);
  color: var(--text-secondary);
  font-family: inherit;
  font-size: 13px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  cursor: pointer;
  transition: all 0.15s ease;
}

.accordion.open .accordion-header {
  border-radius: var(--radius-md) var(--radius-md) 0 0;
}

.accordion-header:hover {
  background: rgba(99, 102, 241, 0.06);
  color: var(--text-primary);
}

.accordion-chevron {
  margin-left: auto;
  transition: transform 0.2s ease;
}

.accordion.open .accordion-chevron {
  transform: rotate(180deg);
}

.accordion-body {
  display: none;
  flex-direction: column;
  gap: 18px;
  padding: 16px;
  border-top: 1px solid var(--border-color);
}

.accordion.open .accordion-body {
  display: flex;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex-shrink: 0;
}

.control-label {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.label-value {
  font-weight: 500;
  color: var(--text-muted);
  font-size: 12px;
  text-transform: none;
  letter-spacing: 0;
}

.control-hint {
  font-size: 12px;
  color: var(--text-muted);
  margin-top: -4px;
}

/* Upload Zone */
.upload-zone {
  border: 1.5px dashed var(--border-color);
  border-radius: var(--radius-md);
  cursor: pointer;
  transition: all 0.2s ease;
  overflow: hidden;
}

.upload-zone:hover {
  border-color: var(--accent);
  background: rgba(99, 102, 241, 0.04);
}

.upload-placeholder {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  padding: 28px;
  color: var(--text-muted);
}

.upload-placeholder svg {
  opacity: 0.5;
}

.upload-placeholder span {
  font-size: 13px;
}

.upload-preview {
  position: relative;
  height: 120px;
}

.upload-preview img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.remove-btn {
  position: absolute;
  top: 8px;
  right: 8px;
  width: 26px;
  height: 26px;
  background: rgba(0, 0, 0, 0.7);
  border: none;
  border-radius: 50%;
  color: white;
  font-size: 12px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
}

.remove-btn:hover {
  background: rgba(239, 68, 68, 0.9);
}

/* Image Position */
.pos-sliders {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.pos-slider-row {
  display: flex;
  align-items: center;
  gap: 10px;
}

.pos-label {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-muted);
  width: 14px;
  text-align: center;
  flex-shrink: 0;
}

.pos-value {
  font-size: 12px;
  color: var(--text-muted);
  width: 36px;
  text-align: right;
  flex-shrink: 0;
  font-variant-numeric: tabular-nums;
}

.reset-pos-btn {
  margin-left: auto;
  padding: 2px 10px;
  background: var(--bg-tertiary);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  color: var(--text-muted);
  font-family: inherit;
  font-size: 11px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.15s ease;
}

.reset-pos-btn:hover {
  border-color: var(--accent);
  color: var(--accent);
}

/* Text Inputs */
.text-input {
  width: 100%;
  background: var(--bg-tertiary);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  padding: 10px 14px;
  color: var(--text-primary);
  font-family: inherit;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s;
  resize: vertical;
}

.text-input:focus {
  border-color: var(--accent);
}

.text-input::placeholder {
  color: var(--text-muted);
}

/* Color Inputs */
.color-input-row {
  display: flex;
  align-items: center;
  gap: 10px;
}

.color-picker {
  width: 40px;
  height: 40px;
  border: none;
  border-radius: var(--radius-sm);
  cursor: pointer;
  background: none;
  padding: 0;
}

.color-picker::-webkit-color-swatch-wrapper {
  padding: 2px;
}

.color-picker::-webkit-color-swatch {
  border: 2px solid var(--border-color);
  border-radius: var(--radius-sm);
}

.color-hex {
  flex: 1;
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: 13px;
}

/* Color Presets */
.color-presets {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.preset-swatch {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  border: 2px solid transparent;
  cursor: pointer;
  transition: all 0.15s ease;
  padding: 0;
}

.preset-swatch:hover {
  transform: scale(1.15);
}

.preset-swatch.active {
  border-color: white;
  box-shadow: 0 0 0 2px var(--bg-secondary), 0 0 0 4px currentColor;
  transform: scale(1.1);
}

/* Range Slider */
.range-input {
  -webkit-appearance: none;
  appearance: none;
  width: 100%;
  height: 6px;
  background: var(--bg-tertiary);
  border-radius: 3px;
  outline: none;
  cursor: pointer;
}

.range-input::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 18px;
  height: 18px;
  background: var(--accent);
  border-radius: 50%;
  cursor: pointer;
  border: 2px solid var(--bg-secondary);
  transition: box-shadow 0.15s;
}

.range-input::-webkit-slider-thumb:hover {
  box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.2);
}

.range-input::-moz-range-thumb {
  width: 18px;
  height: 18px;
  background: var(--accent);
  border-radius: 50%;
  cursor: pointer;
  border: 2px solid var(--bg-secondary);
}

/* Alignment Selector */
.align-selector {
  display: flex;
  gap: 6px;
}

.align-btn {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 10px;
  background: var(--bg-tertiary);
  border: 2px solid var(--border-color);
  border-radius: var(--radius-sm);
  color: var(--text-muted);
  cursor: pointer;
  transition: all 0.15s ease;
}

.align-btn:hover {
  border-color: var(--text-muted);
  color: var(--text-secondary);
}

.align-btn.active {
  border-color: var(--accent);
  background: rgba(99, 102, 241, 0.08);
  color: var(--text-primary);
}

/* Toggle Switch */
.toggle-label {
  cursor: pointer;
}

.toggle-switch {
  position: relative;
  width: 40px;
  height: 22px;
  background: var(--bg-tertiary);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  padding: 0;
  cursor: pointer;
  transition: all 0.2s ease;
}

.toggle-switch.active {
  background: var(--accent);
  border-color: var(--accent);
}

.toggle-knob {
  position: absolute;
  top: 2px;
  left: 2px;
  width: 16px;
  height: 16px;
  background: var(--text-muted);
  border-radius: 50%;
  transition: all 0.2s ease;
}

.toggle-switch.active .toggle-knob {
  left: 20px;
  background: white;
}

/* Mode Selector */
.mode-selector {
  display: flex;
  gap: 6px;
}

.mode-btn {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 10px;
  background: var(--bg-tertiary);
  border: 2px solid var(--border-color);
  border-radius: var(--radius-sm);
  color: var(--text-muted);
  font-family: inherit;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.15s ease;
}

.mode-btn:hover {
  border-color: var(--text-muted);
  color: var(--text-secondary);
}

.mode-btn.active {
  border-color: var(--accent);
  background: rgba(99, 102, 241, 0.08);
  color: var(--text-primary);
}

/* Height Presets */
.height-presets {
  display: flex;
  gap: 6px;
}

.height-preset-btn {
  flex: 1;
  padding: 8px 0;
  background: var(--bg-tertiary);
  border: 2px solid var(--border-color);
  border-radius: var(--radius-sm);
  color: var(--text-muted);
  font-family: inherit;
  font-size: 12px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.15s ease;
}

.height-preset-btn:hover {
  border-color: var(--text-muted);
  color: var(--text-secondary);
}

.height-preset-btn.active {
  border-color: var(--accent);
  background: rgba(99, 102, 241, 0.08);
  color: var(--text-primary);
}

/* Preset Selector */
.preset-selector {
  display: flex;
  gap: 10px;
}

.preset-card {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  padding: 10px;
  background: var(--bg-tertiary);
  border: 2px solid var(--border-color);
  border-radius: var(--radius-md);
  cursor: pointer;
  transition: all 0.2s ease;
  font-family: inherit;
  color: var(--text-secondary);
  font-size: 12px;
  font-weight: 500;
}

.preset-card:hover {
  border-color: var(--text-muted);
}

.preset-card.active {
  border-color: var(--accent);
  background: rgba(99, 102, 241, 0.08);
  color: var(--text-primary);
}

.preset-thumb {
  width: 100%;
  aspect-ratio: 1 / 1;
  border-radius: var(--radius-sm);
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
  position: relative;
  overflow: hidden;
}

.preset-thumb .pt-overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
}

.preset-thumb .pt-gradient {
  position: absolute;
  inset: 0;
  background: linear-gradient(to bottom, transparent 30%, rgba(0, 0, 0, 0.85) 100%);
}

.preset-thumb .pt-lines {
  position: absolute;
  left: 16%;
  right: 16%;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.preset-thumb .pt-lines--bottom {
  top: auto;
  bottom: 14%;
  transform: none;
}

.preset-thumb .pt-line {
  height: 3px;
  border-radius: 2px;
  background: rgba(255, 255, 255, 0.6);
  width: 100%;
}

.preset-thumb .pt-line--short {
  width: 30%;
  background: var(--accent);
}

.preset-thumb .pt-line--med {
  width: 60%;
}

.preset-thumb .pt-line--sub {
  width: 80%;
  height: 2px;
  margin-top: 3px;
  background: rgba(255, 255, 255, 0.35);
}

/* Newspiece thumbnail */
.preset-thumb--newspiece {
  display: flex;
  flex-direction: column;
  background: none;
}

.preset-thumb--newspiece .pt-image-half {
  flex: 1;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
  border-radius: var(--radius-sm) var(--radius-sm) 0 0;
}

.preset-thumb--newspiece .pt-black-half {
  flex: 1;
  background: #000;
  border-radius: 0 0 var(--radius-sm) var(--radius-sm);
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 0 16%;
  gap: 4px;
}

@media (max-width: 1100px) {
  .sidebar {
    width: 100%;
    min-width: unset;
    height: auto;
    position: static;
    border-left: none;
    border-top: 1px solid var(--border-color);
  }
}
</style>
