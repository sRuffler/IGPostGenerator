<template>
  <div class="app-layout">
    <div class="preview-area">
      <h1 class="app-title">📸 IG Post Generator</h1>
      <PostPreview
        ref="postPreview"
        :designMode="designMode"
        :backgroundImage="backgroundImage"
        :imagePositionX="imagePositionX"
        :imagePositionY="imagePositionY"
        :imageScale="imageScale"
        :canvasColor="canvasColor"
        :titleText="titleText"
        :authorName="authorName"
        :highlightText="highlightText"
        :highlightColor="highlightColor"
        :dominantColor="dominantColor"
        :overlayOpacity="overlayOpacity"
        :fontSize="fontSize"
        :preset="preset"
        :textAlign="textAlign"
        :subheaderText="subheaderText"
        :subheaderFontSize="subheaderFontSize"
        :newspieceBottomHeight="newspieceBottomHeight"
        :newspieceBottomColor="newspieceBottomColor"
        :showBottomBorder="showBottomBorder"
        :verticalCenter="verticalCenter"
        :inspirationVerticalAlign="inspirationVerticalAlign"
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
      :designMode="designMode"
      :backgroundImage="backgroundImage"
      :imagePositionX="imagePositionX"
      :imagePositionY="imagePositionY"
      :imageScale="imageScale"
      :canvasColor="canvasColor"
      :titleText="titleText"
      :authorName="authorName"
      :highlightText="highlightText"
      :highlightColor="highlightColor"
      :dominantColor="dominantColor"
      :overlayOpacity="overlayOpacity"
      :fontSize="fontSize"
      :preset="preset"
      :textAlign="textAlign"
      :subheaderText="subheaderText"
      :subheaderFontSize="subheaderFontSize"
      :newspieceBottomHeight="newspieceBottomHeight"
      :newspieceBottomColor="newspieceBottomColor"
      :showBottomBorder="showBottomBorder"
      :verticalCenter="verticalCenter"
      :inspirationVerticalAlign="inspirationVerticalAlign"
      @update:designMode="designMode = $event"
      @update:backgroundImage="backgroundImage = $event"
      @update:imagePositionX="imagePositionX = $event"
      @update:imagePositionY="imagePositionY = $event"
      @update:imageScale="imageScale = $event"
      @update:canvasColor="canvasColor = $event"
      @update:titleText="titleText = $event"
      @update:authorName="authorName = $event"
      @update:highlightText="highlightText = $event"
      @update:highlightColor="highlightColor = $event"
      @update:dominantColor="dominantColor = $event"
      @update:overlayOpacity="overlayOpacity = $event"
      @update:fontSize="fontSize = $event"
      @update:preset="preset = $event"
      @update:textAlign="textAlign = $event"
      @update:subheaderText="subheaderText = $event"
      @update:subheaderFontSize="subheaderFontSize = $event"
      @update:newspieceBottomHeight="newspieceBottomHeight = $event"
      @update:newspieceBottomColor="newspieceBottomColor = $event"
      @update:showBottomBorder="showBottomBorder = $event"
      @update:verticalCenter="verticalCenter = $event"
      @update:inspirationVerticalAlign="inspirationVerticalAlign = $event"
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
      designMode: 'post',
      backgroundImage: null,
      imagePositionX: 50,
      imagePositionY: 50,
      imageScale: 1,
      canvasColor: '#000000',
      titleText: 'The only way to do great work is to love what you do.',
      authorName: 'Steve Jobs',
      highlightText: 'great work',
      highlightColor: '#eab308',
      dominantColor: '#eab308',
      overlayOpacity: 0.55,
      fontSize: 38,
      preset: 'inspiration',
      textAlign: 'left',
      inspirationVerticalAlign: 'center',
      subheaderText: '',
      subheaderFontSize: 18,
      newspieceBottomHeight: 50,
      newspieceBottomColor: '#000000',
      showBottomBorder: false,
      verticalCenter: false
    }
  },
  methods: {
    async downloadPost() {
      const preview = this.$refs.postPreview
      if (!preview) return

      const isReel = this.designMode === 'reel'
      const canvasW = 1080
      const canvasH = isReel ? 1920 : 1080
      const canvas = document.createElement('canvas')
      canvas.width = canvasW
      canvas.height = canvasH
      const ctx = canvas.getContext('2d')

      // Scale factor: preview uses cqi units (0.2cqi per fontSize unit)
      // so all sizes are proportional to the container width.
      // The original px values were designed for a 500px wide preview,
      // so always use 500 as the reference to keep downloads consistent.
      const sf = canvasW / 500

      // Fill canvas background colour
      ctx.fillStyle = this.canvasColor
      ctx.fillRect(0, 0, canvasW, canvasH)

      // Draw background
      if (this.backgroundImage) {
        await new Promise((resolve) => {
          const img = new Image()
          img.crossOrigin = 'anonymous'
          img.onload = () => {
            // Cover fit with position offsets and scale
            const posX = this.imagePositionX / 100
            const posY = this.imagePositionY / 100
            const userScale = this.imageScale
            if (this.preset === 'newspiece') {
              // Image confined to top portion
              const imgRegionH = canvasH * (1 - this.newspieceBottomHeight / 100)
              const baseScale = Math.max(canvasW / img.width, imgRegionH / img.height)
              const scale = baseScale * userScale
              const w = img.width * scale
              const h = img.height * scale
              const x = (canvasW - w) * posX
              const y = (imgRegionH - h) * posY
              ctx.save()
              ctx.beginPath()
              ctx.rect(0, 0, canvasW, imgRegionH)
              ctx.clip()
              ctx.drawImage(img, x, y, w, h)
              ctx.restore()
            } else {
              const baseScale = Math.max(canvasW / img.width, canvasH / img.height)
              const scale = baseScale * userScale
              const w = img.width * scale
              const h = img.height * scale
              const x = (canvasW - w) * posX
              const y = (canvasH - h) * posY
              ctx.drawImage(img, x, y, w, h)
            }
            resolve()
          }
          img.src = this.backgroundImage
        })
      } else {
        // Gradient fallback
        const grad = ctx.createLinearGradient(0, 0, canvasW, canvasH)
        grad.addColorStop(0, '#1a1a2e')
        grad.addColorStop(0.5, '#16213e')
        grad.addColorStop(1, '#0f3460')
        ctx.fillStyle = grad
        if (this.preset === 'newspiece') {
          ctx.fillRect(0, 0, canvasW, canvasH * (1 - this.newspieceBottomHeight / 100))
        } else {
          ctx.fillRect(0, 0, canvasW, canvasH)
        }
      }

      // Draw overlay
      const isNewspiece = this.preset === 'newspiece'
      if (isNewspiece) {
        const bottomFrac = this.newspieceBottomHeight / 100
        const splitY = canvasH * (1 - bottomFrac)
        const btmCol = this.newspieceBottomColor
        // Parse bottom color to RGB for gradient
        const r = parseInt(btmCol.slice(1, 3), 16)
        const g = parseInt(btmCol.slice(3, 5), 16)
        const b = parseInt(btmCol.slice(5, 7), 16)
        // Solid bottom section
        ctx.fillStyle = btmCol
        ctx.fillRect(0, splitY, canvasW, canvasH - splitY)
        // Gradient fade bleeding above the split
        const fadeTop = splitY - canvasH * 0.15
        const grad = ctx.createLinearGradient(0, fadeTop, 0, splitY + canvasH * 0.02)
        grad.addColorStop(0, `rgba(${r}, ${g}, ${b}, 0)`)
        grad.addColorStop(0.6, `rgba(${r}, ${g}, ${b}, 0.6)`)
        grad.addColorStop(1, `rgba(${r}, ${g}, ${b}, 1)`)
        ctx.fillStyle = grad
        ctx.fillRect(0, fadeTop, canvasW, splitY + canvasH * 0.02 - fadeTop)
        // Bottom section border
        if (this.showBottomBorder) {
          ctx.fillStyle = this.dominantColor
          ctx.fillRect(0, splitY, canvasW, 4 * sf)
        }
      } else if (this.preset === 'editorial') {
        // Gradient overlay: transparent top, fades through opacity, solid black bottom
        const grad = ctx.createLinearGradient(0, 0, 0, canvasH)
        grad.addColorStop(0, 'rgba(0, 0, 0, 0)')
        grad.addColorStop(0.3, 'rgba(0, 0, 0, 0)')
        grad.addColorStop(0.45, `rgba(0, 0, 0, ${this.overlayOpacity * 0.5})`)
        grad.addColorStop(0.55, `rgba(0, 0, 0, ${this.overlayOpacity})`)
        grad.addColorStop(0.7, 'rgba(0, 0, 0, 1)')
        grad.addColorStop(1, 'rgba(0, 0, 0, 1)')
        ctx.fillStyle = grad
        ctx.fillRect(0, 0, canvasW, canvasH)
      } else {
        ctx.fillStyle = `rgba(0, 0, 0, ${this.overlayOpacity})`
        ctx.fillRect(0, 0, canvasW, canvasH)
      }

      const pad = 48 * sf

      // Measure text for layout
      const titleFontSize = this.fontSize * sf
      ctx.font = `700 ${titleFontSize}px "Playfair Display", Georgia, serif`
      ctx.letterSpacing = '0px'
      const maxWidth = canvasW - 96 * sf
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
      const authorFontSize = 14 * sf
      const authorLineHeight = authorFontSize * 1.4

      // Pre-compute author lines for height calculation
      ctx.font = `500 ${authorFontSize}px "Inter", sans-serif`
      ctx.letterSpacing = `${2 * sf}px`
      const authorText = this.authorName.toUpperCase()
      const authorMaxWidth = maxWidth - 46 * sf
      const authorWords = authorText.split(' ')
      const authorLines = []
      let authorLine = ''
      for (const word of authorWords) {
        const testLine = authorLine ? authorLine + ' ' + word : word
        if (ctx.measureText(testLine).width > authorMaxWidth && authorLine) {
          authorLines.push(authorLine)
          authorLine = word
        } else {
          authorLine = testLine
        }
      }
      if (authorLine) authorLines.push(authorLine)
      const authorBlockH = authorLines.length * authorLineHeight

      const isEditorial = this.preset === 'editorial'
      const isNoAuthorPreset = isEditorial || isNewspiece
      const totalContentHeight = isNoAuthorPreset
        ? titleBlockHeight
        : quoteMarkHeight + quoteGap + titleBlockHeight + authorGap + authorBlockH

      // Compute vertical offset based on preset
      let offsetY
      if (isNewspiece) {
        const topOfBottom = canvasH * (1 - this.newspieceBottomHeight / 100)
        const bottomSectionH = canvasH - topOfBottom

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
        offsetY = canvasH - totalContentHeight - bottomPad
      } else {
        // Inspiration preset
        const pad48 = 48 * sf
        if (this.inspirationVerticalAlign === 'top') {
          offsetY = pad48
        } else if (this.inspirationVerticalAlign === 'bottom') {
          offsetY = canvasH - totalContentHeight - pad48
        } else {
          offsetY = (canvasH - totalContentHeight) / 2
        }
      }

      // Text alignment helper
      const align = this.textAlign
      const getLineX = (lineWidth) => {
        if (align === 'center') return (canvasW - lineWidth) / 2
        if (align === 'right') return canvasW - pad - lineWidth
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
      ctx.letterSpacing = '0px'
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
          // Build regex that matches any of the highlight words individually
          const words = hl.split(/\s+/).filter(Boolean)
          const pattern = words.map(w => w.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')).join('|')
          let regex
          try {
            regex = new RegExp(`(${pattern})`, 'gi')
          } catch {
            regex = null
          }
          if (regex) {
            const parts = line.split(regex).filter((p) => p !== '')
            let x = lineX
            parts.forEach((part) => {
              const isHighlight = words.some(w => part.toLowerCase() === w.toLowerCase())
              ctx.fillStyle = isHighlight ? this.highlightColor : '#ffffff'
              ctx.font = `700 ${titleFontSize}px "Playfair Display", Georgia, serif`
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
      })

      // Author section (inspiration only)
      if (!isNoAuthorPreset) {
        ctx.font = `500 ${authorFontSize}px "Inter", sans-serif`
        ctx.letterSpacing = `${2 * sf}px`

        const authorY = textStartY + lines.length * lineHeight + titleFontSize + authorGap * 0.5
        const firstLineX = getLineX(32 * sf + 14 * sf + ctx.measureText(authorLines[0] || '').width)

        // Draw accent line next to first line
        ctx.fillStyle = this.dominantColor
        ctx.fillRect(firstLineX, authorY, 32 * sf, 2 * sf)

        // Draw author text lines
        ctx.fillStyle = 'rgba(255, 255, 255, 0.7)'
        authorLines.forEach((aLine, i) => {
          ctx.fillText(aLine, firstLineX + 46 * sf, authorY + 4 * sf + i * authorLineHeight)
        })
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
      link.download = isReel ? 'ig-reel.png' : 'ig-post.png'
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
    padding: 16px;
    gap: 16px;
  }
}
</style>
