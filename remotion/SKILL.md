---
name: remotion-best-practices
description: Best practices for Remotion — Video creation in React. Use when building video features, animations, slideshows, Ken Burns effects, or any programmatic video generation from property photos.
license: MIT
metadata:
  author: remotion
  version: "1.0.0"
  organization: Remotion
  source: https://github.com/remotion-dev/skills
  security_audit: PASSED — Official Remotion team, MIT license, markdown only
---

# Remotion Best Practices — Video Creation in React

## When to Use

Use this skill whenever dealing with Remotion code for video generation, animations, slideshows, or any programmatic video creation — especially for PropAds property video features.

## Core Concepts

### Composition = Video Template
```typescript
import { Composition } from 'remotion';

export const RemotionRoot = () => {
  return (
    <Composition
      id="PropertySlideshow"
      component={PropertySlideshow}
      durationInFrames={300} // 10 seconds at 30fps
      fps={30}
      width={1080}
      height={1350} // 4:5 for Instagram Feed
    />
  );
};
```

### Animation Basics
```typescript
import { useCurrentFrame, interpolate, spring, useVideoConfig } from 'remotion';

function KenBurnsEffect({ src }: { src: string }) {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();

  // Smooth zoom from 1x to 1.3x
  const scale = interpolate(frame, [0, 150], [1, 1.3], {
    extrapolateRight: 'clamp',
  });

  // Spring-based pan
  const translateX = spring({ frame, fps, from: 0, to: -50 });

  return (
    <img
      src={src}
      style={{
        transform: `scale(${scale}) translateX(${translateX}px)`,
        width: '100%',
        height: '100%',
        objectFit: 'cover',
      }}
    />
  );
}
```

### Sequencing Scenes
```typescript
import { Sequence } from 'remotion';

function PropertyVideo({ photos }: { photos: string[] }) {
  return (
    <>
      {photos.map((photo, i) => (
        <Sequence key={i} from={i * 90} durationInFrames={90}>
          <KenBurnsEffect src={photo} />
        </Sequence>
      ))}
    </>
  );
}
```

## PropAds-Specific Patterns

### Property Slideshow (Ken Burns + Text Overlay)
```typescript
function PropertySlide({ photo, caption, price }: SlideProps) {
  const frame = useCurrentFrame();
  const opacity = interpolate(frame, [0, 15, 75, 90], [0, 1, 1, 0]);

  return (
    <div style={{ position: 'relative', width: '100%', height: '100%' }}>
      <KenBurnsEffect src={photo} />
      <div style={{
        position: 'absolute',
        bottom: 80,
        left: 40,
        right: 40,
        opacity,
      }}>
        <h2 style={{ color: 'white', fontSize: 48, textShadow: '2px 2px 8px rgba(0,0,0,0.8)' }}>
          {caption}
        </h2>
        <p style={{ color: '#00CFFF', fontSize: 36 }}>{price}</p>
      </div>
    </div>
  );
}
```

### Format Sizes for Meta Ads
```typescript
// Stories/Reels: 9:16
{ width: 1080, height: 1920 }

// Feed: 4:5
{ width: 1080, height: 1350 }

// Square: 1:1
{ width: 1080, height: 1080 }
```

## Available Rule Files

For detailed guidance on specific topics, reference these rule files from the official repo:

- **animations.md** — Fundamental animation skills (interpolate, spring, easing)
- **compositions.md** — Defining compositions, stills, folders, default props
- **sequencing.md** — Sequencing patterns: delay, trim, limit duration
- **timing.md** — Interpolation curves: linear, easing, spring animations
- **transitions.md** — Scene transition patterns
- **text-animations.md** — Typography and text animation patterns
- **audio.md** — Using audio: importing, trimming, volume, speed, pitch
- **audio-visualization.md** — Spectrum bars, waveforms, bass-reactive effects
- **voiceover.md** — AI-generated voiceover with ElevenLabs TTS
- **videos.md** — Embedding videos: trimming, volume, speed, looping
- **images.md** — Embedding images with the Img component
- **assets.md** — Importing images, videos, audio, and fonts
- **fonts.md** — Loading Google Fonts and local fonts
- **tailwind.md** — Using TailwindCSS in Remotion
- **3d.md** — 3D content with Three.js and React Three Fiber
- **charts.md** — Chart and data visualization patterns
- **maps.md** — Mapbox map animations
- **calculate-metadata.md** — Dynamic composition duration/dimensions/props
- **parameters.md** — Make videos parametrizable with Zod schema
- **subtitles.md** — Captions and subtitle handling
- **ffmpeg.md** — FFmpeg operations (trimming, silence detection)
- **gifs.md** — GIF display synchronized with timeline
- **lottie.md** — Lottie animation embedding
- **light-leaks.md** — Light leak overlay effects

## Setup

```bash
npx create-video@latest
# or add to existing project:
npm install remotion @remotion/cli @remotion/player
```

## Rendering

```bash
# Preview
npx remotion preview

# Render to MP4
npx remotion render PropertySlideshow out.mp4

# Server-side rendering (for production)
npx remotion lambda render PropertySlideshow
```

## References

- https://www.remotion.dev/docs
- https://github.com/remotion-dev/skills
