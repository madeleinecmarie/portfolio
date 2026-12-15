<template>
  <div class="skiing" aria-hidden="true">
    <div class="glide">
      <svg class="skier" viewBox="0 0 64 56">
        <g class="arm arm-back">
          <path d="M35 19 L41 25 L47 24" />
          <line class="pole" x1="47" y1="23" x2="36" y2="50" />
        </g>
        <g class="leg leg-back">
          <path d="M26 32 L33 40 L28 49" />
        </g>
        <g class="ski ski-back">
          <line x1="14" y1="50" x2="42" y2="50" />
        </g>
        <circle class="head" cx="41" cy="12" r="4" />
        <line x1="37" y1="17" x2="26" y2="32" />
        <g class="leg leg-front">
          <path d="M26 32 L33 40 L28 49" />
        </g>
        <g class="ski ski-front">
          <line x1="14" y1="50" x2="42" y2="50" />
        </g>
        <g class="arm arm-front">
          <path d="M35 19 L41 25 L47 24" />
          <line class="pole" x1="47" y1="23" x2="36" y2="50" />
        </g>
      </svg>
    </div>
    <div class="tracks" />
  </div>
</template>

<style scoped>
.skiing {
  position: relative;
  height: 76px;
  overflow: hidden;
}

.tracks {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 12px;
  height: 5px;
  border-top: 1.5px solid var(--accent);
  border-bottom: 1.5px solid var(--accent);
  opacity: 0.3;
}

.glide {
  position: absolute;
  bottom: 9px;
  left: -80px;
  animation: glide 12s linear infinite;
}

.skier {
  display: block;
  width: 64px;
  height: 56px;
  fill: none;
  stroke: var(--accent);
  stroke-width: 2;
  stroke-linecap: round;
  stroke-linejoin: round;
  overflow: visible;
}

.head {
  fill: var(--accent);
}

.pole {
  stroke-width: 1.4;
}

.arm,
.leg {
  transform-box: view-box;
}

.arm {
  transform-origin: 35px 19px;
}

.leg {
  transform-origin: 26px 32px;
}

.arm-front {
  animation: swing-a 1.2s ease-in-out infinite;
}

.arm-back {
  animation: swing-b 1.2s ease-in-out infinite;
}

.leg-front {
  animation: stride-a 1.2s ease-in-out infinite;
}

.leg-back {
  animation: stride-b 1.2s ease-in-out infinite;
}

.ski-front {
  animation: slide-a 1.2s ease-in-out infinite;
}

.ski-back {
  animation: slide-b 1.2s ease-in-out infinite;
}

@keyframes glide {
  to {
    left: calc(100% + 16px);
  }
}

@keyframes swing-a {
  0%,
  100% {
    transform: rotate(-15deg);
  }

  50% {
    transform: rotate(55deg);
  }
}

@keyframes swing-b {
  0%,
  100% {
    transform: rotate(55deg);
  }

  50% {
    transform: rotate(-15deg);
  }
}

@keyframes stride-a {
  0%,
  100% {
    transform: rotate(20deg);
  }

  50% {
    transform: rotate(-20deg);
  }
}

@keyframes stride-b {
  0%,
  100% {
    transform: rotate(-20deg);
  }

  50% {
    transform: rotate(20deg);
  }
}

@keyframes slide-a {
  0%,
  100% {
    transform: translateX(-6px);
  }

  50% {
    transform: translateX(6px);
  }
}

@keyframes slide-b {
  0%,
  100% {
    transform: translateX(6px);
  }

  50% {
    transform: translateX(-6px);
  }
}

@media (prefers-reduced-motion: reduce) {
  .glide {
    left: calc(50% - 32px);
  }
}
</style>
