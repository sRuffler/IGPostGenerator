<template>
  <div class="app-layout">
    <div class="preview-area">
      <h1 class="app-title">📸 IG Post Generator</h1>
      <PostPreview
        ref="postPreview"
        :backgroundImage="backgroundImage"
        :titleText="titleText"
        :authorName="authorName"
        :highlightText="highlightText"
        :highlightColor="highlightColor"
        :dominantColor="dominantColor"
        :overlayOpacity="overlayOpacity"
        :fontSize="fontSize"
        :preset="preset"
        :textAlign="textAlign"
        :showAccentLine="showAccentLine"
        :subheaderText="subheaderText"
        :subheaderFontSize="subheaderFontSize"
        :newspieceBottomHeight="newspieceBottomHeight"
        :showBottomBorder="showBottomBorder"
        :verticalCenter="verticalCenter"
      />
      <button class="download-btn" @click="downloadPost">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
          <polyline points="7 10 12 15 17 10"/>
          <line x1="12" y1="15" x2="12" y2="3"/>
        </svg>
        Download Post
      </button>
    </div>
    <SettingsSidebar
      :backgroundImage="backgroundImage"
      :titleText="titleText"
      :authorName="authorName"
      :highlightText="highlightText"
      :highlightColor="highlightColor"
      :dominantColor="dominantColor"
      :overlayOpacity="overlayOpacity"
      :fontSize="fontSize"
      :preset="preset"
      :textAlign="textAlign"
      :showAccentLine="showAccentLine"
      :subheaderText="subheaderText"
      :subheaderFontSize="subheaderFontSize"
      :newspieceBottomHeight="newspieceBottomHeight"
      :showBottomBorder="showBottomBorder"
      :verticalCenter="verticalCenter"
      @update:backgroundImage="backgroundImage = $event"
      @update:titleText="titleText = $event"
      @update:authorName="authorName = $event"
      @update:highlightText="highlightText = $event"
      @update:highlightColor="highlightColor = $event"
      @update:dominantColor="dominantColor = $event"
      @update:overlayOpacity="overlayOpacity = $event"
      @update:fontSize="fontSize = $event"
      @update:preset="preset = $event"
      @update:textAlign="textAlign = $event"
      @update:showAccentLine="showAccentLine = $event"
      @update:subheaderText="subheaderText = $event"
      @update:subheaderFontSize="subheaderFontSize = $event"
      @update:newspieceBottomHeight="newspieceBottomHeight = $event"
      @update:showBottomBorder="showBottomBorder = $event"
      @update:verticalCenter="verticalCenter = $event"
    />
  </div>
</template>

<script>
import PostPreview from './components/PostPreview.vue'
import SettingsSidebar from './components/SettingsSidebar.vue'

export default {
  name: 'App',
  components: {
    PostPreview,
    SettingsSidebar
  },
  data() {
    return {
      backgroundImage: null,
      titleText: 'The only way to do great work is to love what you do.',
      authorName: 'Steve Jobs',
      highlightText: 'great work',
      highlightColor: '#6366f1',
      dominantColor: '#6366f1',
      overlayOpacity: 0.55,
      fontSize: 38,
      preset: 'inspiration',
      textAlign: 'left',
      showAccentLine: true,
      subheaderText: '',
      subheaderFontSize: 18,
      newspieceBottomHeight: 50,
      showBottomBorder: false,
      verticalCenter: false
    }
  },
  methods: {
    async downloadPost() {
      const preview = this.$refs.postPreview
      if (!preview) return

      const size = 1080
      const canvas = document.createElement('canvas')
      canvas.width = size
      canvas.height = size
      const ctx = canvas.getContext('2d')

      // Draw background
      if (this.backgroundImage) {
        await new Promise((resolve) => {
          const img = new Image()
          img.crossOrigin = 'anonymous'
          img.onload = () => {
            // Cover fit
            if (this.preset === 'newspiece') {
              // Image confined to top portion
              const imgRegionH = size * (1 - this.newspieceBottomHeight / 100)
              const scale = Math.max(size / img.width, imgRegionH / img.height)
              const w = img.width * scale
              const h = img.height * scale
              const x = (size - w) / 2
              const y = (imgRegionH - h) / 2
              ctx.save()
              ctx.beginPath()
              ctx.rect(0, 0, size, imgRegionH)
              ctx.clip()
              ctx.drawImage(img, x, y, w, h)
              ctx.restore()
            } else {
              const scale = Math.max(size / img.width, size / img.height)
              const w = img.width * scale
              const h = img.height * scale
              const x = (size - w) / 2
              const y = (size - h) / 2
              ctx.drawImage(img, x, y, w, h)
            }
            resolve()
          }
          img.src = this.backgroundImage
        })
      } else {
        // Gradient fallback
        const grad = ctx.createLinearGradient(0, 0, size, size)
        grad.addColorStop(0, '#1a1a2e')
        grad.addColorStop(0.5, '#16213e')
        grad.addColorStop(1, '#0f3460')
        ctx.fillStyle = grad
        if (this.preset === 'newspiece') {
          ctx.fillRect(0, 0, size, size * (1 - this.newspieceBottomHeight / 100))
        } else {
          ctx.fillRect(0, 0, size, size)
        }
      }

      // Draw overlay
      const isNewspiece = this.preset === 'newspiece'
      if (isNewspiece) {
        const bottomFrac = this.newspieceBottomHeight / 100
        const splitY = size * (1 - bottomFrac)
        // Solid black bottom section
        ctx.fillStyle = '#000000'
        ctx.fillRect(0, splitY, size, size - splitY)
        // Gradient fade bleeding above the split
        const fadeTop = splitY - size * 0.15
        const grad = ctx.createLinearGradient(0, fadeTop, 0, splitY + size * 0.02)
        grad.addColorStop(0, 'rgba(0, 0, 0, 0)')
        grad.addColorStop(0.6, 'rgba(0, 0, 0, 0.6)')
        grad.addColorStop(1, 'rgba(0, 0, 0, 1)')
        ctx.fillStyle = grad
        ctx.fillRect(0, fadeTop, size, splitY + size * 0.02 - fadeTop)
        // Bottom section border
        if (this.showBottomBorder) {
          ctx.fillStyle = this.dominantColor
          ctx.fillRect(0, splitY, size, 4 * (size / 500))
        }
      } else if (this.preset === 'editorial') {
        // Gradient overlay: transparent top, fades through opacity, solid black bottom
        const grad = ctx.createLinearGradient(0, 0, 0, size)
        grad.addColorStop(0, 'rgba(0, 0, 0, 0)')
        grad.addColorStop(0.3, 'rgba(0, 0, 0, 0)')
        grad.addColorStop(0.45, `rgba(0, 0, 0, ${this.overlayOpacity * 0.5})`)
        grad.addColorStop(0.55, `rgba(0, 0, 0, ${this.overlayOpacity})`)
        grad.addColorStop(0.7, 'rgba(0, 0, 0, 1)')
        grad.addColorStop(1, 'rgba(0, 0, 0, 1)')
        ctx.fillStyle = grad
        ctx.fillRect(0, 0, size, size)
      } else {
        ctx.fillStyle = `rgba(0, 0, 0, ${this.overlayOpacity})`
        ctx.fillRect(0, 0, size, size)
      }

      // Accent line
      if (this.showAccentLine) {
        ctx.fillStyle = this.dominantColor
        ctx.fillRect(0, 0, size, 8)
      }

      // Scale factor (preview is ~500px, canvas is 1080px)
      const sf = size / 500
      const pad = 48 * sf

      // Measure text for layout
      const titleFontSize = this.fontSize * sf
      ctx.font = `700 ${titleFontSize}px "Playfair Display", Georgia, serif`
      const maxWidth = size - 96 * sf
      const lineHeight = titleFontSize * 1.35

      // Word-wrap title into lines
      const words = this.titleText.split(' ')
      const lines = []
      let currentLine = ''
      for (const word of words) {
        const testLine = currentLine ? currentLine + ' ' + word : word
        if (ctx.measureText(testLine).width > maxWidth && currentLine) {
          lines.push(currentLine)
          currentLine = word
        } else {
          currentLine = testLine
        }
      }
      if (currentLine) lines.push(currentLine)

      const quoteMarkHeight = 80 * sf * 0.8
      const quoteGap = 8 * sf
      const titleBlockHeight = lines.length * lineHeight
      const authorGap = 32 * sf
      const authorLineH = 14 * sf

      const isEditorial = this.preset === 'editorial'
      const isNoAuthorPreset = isEditorial || isNewspiece
      const totalContentHeight = isNoAuthorPreset
        ? titleBlockHeight
        : quoteMarkHeight + quoteGap + titleBlockHeight + authorGap + authorLineH

      // Compute vertical offset based on preset
      let offsetY
      if (isNewspiece) {
        const topOfBottom = size * (1 - this.newspieceBottomHeight / 100)
        const bottomSectionH = size - topOfBottom

        if (this.verticalCenter) {
          // Pre-calculate total content height including subheader
          let npContentH = titleBlockHeight
          if (this.subheaderText) {
            const subFs = this.subheaderFontSize * sf
            ctx.font = `400 ${subFs}px "Inter", sans-serif`
            const subWords = this.subheaderText.split(' ')
            const subLines = []
            let subLine = ''
            for (const word of subWords) {
              const testLine = subLine ? subLine + ' ' + word : word
              if (ctx.measureText(testLine).width > maxWidth && subLine) {
                subLines.push(subLine)
                subLine = word
              } else {
                subLine = testLine
              }
            }
            if (subLine) subLines.push(subLine)
            npContentH += 8 * sf + subLines.length * (subFs * 1.4)
          }
          offsetY = topOfBottom + (bottomSectionH - npContentH) / 2
        } else {
          offsetY = topOfBottom + 24 * sf
        }
      } else if (isEditorial) {
        const bottomPad = 48 * sf
        offsetY = size - totalContentHeight - bottomPad
      } else {
        offsetY = (size - totalContentHeight) / 2
      }

      // Text alignment helper
      const align = this.textAlign
      const getLineX = (lineWidth) => {
        if (align === 'center') return (size - lineWidth) / 2
        if (align === 'right') return size - pad - lineWidth
        return pad
      }

      // Quote mark (inspiration only)
      if (!isNoAuthorPreset) {
        ctx.font = `800 ${80 * sf}px "Playfair Display", Georgia, serif`
        const qmWidth = ctx.measureText('\u201C \u201D').width
        ctx.fillStyle = this.dominantColor
        ctx.globalAlpha = 0.9
        ctx.fillText('\u201C \u201D', getLineX(qmWidth), offsetY + quoteMarkHeight)
        ctx.globalAlpha = 1.0
      }

      // Title text
      ctx.font = `700 ${titleFontSize}px "Playfair Display", Georgia, serif`
      const textStartY = isNoAuthorPreset
        ? offsetY
        : offsetY + quoteMarkHeight + quoteGap

      lines.forEach((line, i) => {
        ctx.font = `700 ${titleFontSize}px "Playfair Display", Georgia, serif`
        const y = textStartY + i * lineHeight + titleFontSize
        const fullWidth = ctx.measureText(line).width
        const lineX = getLineX(fullWidth)
        const hl = this.highlightText.trim()
        if (hl) {
          let regex
          try {
            regex = new RegExp(`(${hl.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')})`, 'gi')
          } catch {
            regex = null
          }
          if (regex) {
            const parts = line.split(regex).filter((p) => p !== '')
            if (parts.length > 1) {
              let x = lineX
              parts.forEach((part) => {
                const isHighlight = part.toLowerCase() === hl.toLowerCase()
                ctx.fillStyle = isHighlight ? this.highlightColor : '#ffffff'
                ctx.fillText(part, x, y)
                x += ctx.measureText(part).width
              })
            } else {
              ctx.fillStyle = '#ffffff'
              ctx.fillText(line, lineX, y)
            }
          } else {
            ctx.fillStyle = '#ffffff'
            ctx.fillText(line, lineX, y)
          }
        } else {
          ctx.fillStyle = '#ffffff'
          ctx.fillText(line, lineX, y)
        }
      })

      // Author section (inspiration only)
      if (!isNoAuthorPreset) {
        const authorY = textStartY + lines.length * lineHeight + titleFontSize + authorGap * 0.5
        ctx.font = `500 ${14 * sf}px "Inter", sans-serif`
        const authorTextWidth = ctx.measureText(this.authorName.toUpperCase()).width
        const authorTotalWidth = 32 * sf + 14 * sf + authorTextWidth
        const authorLineX = getLineX(authorTotalWidth)
        ctx.fillStyle = this.dominantColor
        ctx.fillRect(authorLineX, authorY, 32 * sf, 2 * sf)

        ctx.fillStyle = 'rgba(255, 255, 255, 0.7)'
        ctx.letterSpacing = `${2 * sf}px`
        ctx.fillText(this.authorName.toUpperCase(), authorLineX + 46 * sf, authorY + 4 * sf)
      }

      // Subheader text (newspiece only)
      if (isNewspiece && this.subheaderText) {
        const subFontSize = this.subheaderFontSize * sf
        ctx.font = `400 ${subFontSize}px "Inter", sans-serif`
        ctx.fillStyle = 'rgba(255, 255, 255, 0.7)'
        ctx.letterSpacing = '0px'
        const subY = textStartY + lines.length * lineHeight + titleFontSize + 8 * sf

        // Word-wrap subheader
        const subWords = this.subheaderText.split(' ')
        const subLines = []
        let subLine = ''
        for (const word of subWords) {
          const testLine = subLine ? subLine + ' ' + word : word
          if (ctx.measureText(testLine).width > maxWidth && subLine) {
            subLines.push(subLine)
            subLine = word
          } else {
            subLine = testLine
          }
        }
        if (subLine) subLines.push(subLine)

        const subLineHeight = subFontSize * 1.4
        subLines.forEach((line, i) => {
          const lineW = ctx.measureText(line).width
          const lx = getLineX(lineW)
          ctx.fillText(line, lx, subY + i * subLineHeight)
        })
      }

      // Download
      const link = document.createElement('a')
      link.download = 'ig-post.png'
      link.href = canvas.toDataURL('image/png')
      link.click()
    }
  }
}
</script>

<style scoped>
.app-layout {
  display: flex;
  min-height: 100vh;
}

.preview-area {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px;
  gap: 24px;
}

.app-title {
  font-size: 20px;
  font-weight: 600;
  color: var(--text-secondary);
  letter-spacing: -0.3px;
}

.download-btn {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 14px 32px;
  background: var(--accent);
  color: white;
  border: none;
  border-radius: var(--radius-md);
  font-size: 15px;
  font-weight: 600;
  font-family: inherit;
  cursor: pointer;
  transition: all 0.2s ease;
  letter-spacing: -0.2px;
}

.download-btn:hover {
  background: var(--accent-hover);
  transform: translateY(-1px);
  box-shadow: 0 4px 20px rgba(99, 102, 241, 0.35);
}

@media (max-width: 1100px) {
  .app-layout {
    flex-direction: column;
  }
  .preview-area {
    padding: 24px;
  }
}
</style>
