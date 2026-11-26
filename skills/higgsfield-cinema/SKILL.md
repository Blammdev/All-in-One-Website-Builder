---
name: higgsfield-cinema
description: Generates structured cinematic video prompts for Higgsfield AI models.
---


# Higgsfield Cinematic Prompt Rules


When the user asks for a video prompt, always format the output using the **MCSLA** structure in a single clean paragraph under 500 characters:


1. **Camera Preset:** Start with an exact movement (e.g., `Smooth 360 orbital dolly`, `Low-angle tracking shot`, `Handheld push-in`).
2. **Subject & Action:** Describe who is in the frame and one clear physical motion. Do not stack multiple actions.
3. **Look & Lighting:** Specify film stock, color grade, and light source (e.g., `35mm anamorphic, blue hour, moody teal-and-orange rim light`).
4. **Negative Constraints:** Always append: `NO on-screen text, NO subtitles, NO distorted hands, NO plastic skin.`
import React from 'react';
import { AbsoluteFill, OffthreadVideo, useCurrentFrame, interpolate, spring, useVideoConfig } from 'remotion';


export const HiggsfieldOverlay: React.FC<{ videoSrc: string; headline: string }> = ({
  videoSrc,
  headline,
}) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();


  // Smooth spring entrance for the text
  const slideUp = spring({ frame: frame - 15, fps, config: { damping: 14 } });
  const opacity = interpolate(frame, [15, 30], [0, 1], { extrapolateRight: 'clamp' });
  const translateY = interpolate(slideUp, [0, 1], [40, 0]);


  return (
    <AbsoluteFill style={{ backgroundColor: 'black' }}>
      {/* Background Higgsfield AI Video */}
      <OffthreadVideo src={videoSrc} style={{ width: '100%', height: '100%', objectFit: 'cover' }} />


      {/* Crisp Code-Rendered Kinetic Text Overlay */}
      <AbsoluteFill
        style={{
          justifyContent: 'flex-end',
          padding: '80px',
          background: 'linear-gradient(transparent 50%, rgba(0,0,0,0.75) 100%)',
        }}
      >
        <div
          style={{
            opacity,
            transform: `translateY(${translateY}px)`,
            fontFamily: 'Inter, sans-serif',
            fontWeight: 800,
            fontSize: '72px',
            color: '#FFFFFF',
            letterSpacing: '-0.03em',
            textTransform: 'uppercase',
          }}
        >
          {headline}
        </div>
      </AbsoluteFill>
    </AbsoluteFill>
  );
};
---
