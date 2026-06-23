<script setup lang="ts">
const currentYear = new Date().getFullYear()

const quickLinks = [
  { label: 'About ITI',   href: 'https://www.iti.gov.eg/en/about' },
  { label: 'Branches',    href: 'https://www.iti.gov.eg/en/branches' },
  { label: 'News',        href: 'https://www.iti.gov.eg/en/news' },
  { label: 'Contact Us',  href: 'https://www.iti.gov.eg/en/contact' },
]
</script>

<template>
  <footer aria-label="Site footer" style="background-color: #110808;">

    <!-- Main content -->
    <div class="max-w-content mx-auto px-8 py-10 grid grid-cols-1 md:grid-cols-[2fr_1fr_1.5fr] gap-10">

      <!-- Col 1 — Brand + description -->
      <div class="flex flex-col gap-4">
        <img
          src="@/assets/images/itiLogo.png"
          alt="Information Technology Institute"
          class="h-10 w-auto object-contain self-start select-none"
          style="filter: brightness(0) invert(1);"
          draggable="false"
        />
        <p class="font-sans text-sm leading-relaxed" style="color: rgba(255,255,255,0.55);">
          Over 30 years, ITI has kept updating its training portfolio through continuous
          monitoring of future global tech trends, as well as the country's national and mega
          projects; sustaining its graduates' employment percentage to 85% prior to graduation.
        </p>
      </div>

      <!-- Col 2 — Quick Links -->
      <div class="flex flex-col gap-4">
        <h4
          class="font-display text-[11px] font-semibold tracking-widest uppercase"
          style="color: rgba(255,255,255,0.4);"
        >
          Quick Links
        </h4>
        <ul class="flex flex-col gap-2.5">
          <li v-for="link in quickLinks" :key="link.label">
            <a
              :href="link.href"
              target="_blank"
              rel="noopener noreferrer"
              class="font-sans text-sm transition-colors"
              style="color: rgba(255,255,255,0.65);"
              @mouseenter="(e) => ((e.currentTarget as HTMLElement).style.color = '#ffffff')"
              @mouseleave="(e) => ((e.currentTarget as HTMLElement).style.color = 'rgba(255,255,255,0.65)')"
            >
              {{ link.label }}
            </a>
          </li>
        </ul>
      </div>

      <!-- Col 3 — Keep in touch -->
      <div class="flex flex-col gap-4">
        <h4
          class="font-display text-[11px] font-semibold tracking-widest uppercase"
          style="color: rgba(255,255,255,0.4);"
        >
          Keep in Touch
        </h4>
        <div class="flex flex-col gap-3">
          <!-- Phone -->
          <a
            href="tel:17002"
            class="flex items-center gap-2 font-sans text-sm transition-colors"
            style="color: rgba(255,255,255,0.65);"
            @mouseenter="(e) => ((e.currentTarget as HTMLElement).style.color = '#ffffff')"
            @mouseleave="(e) => ((e.currentTarget as HTMLElement).style.color = 'rgba(255,255,255,0.65)')"
          >
            <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5 shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.75" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
            </svg>
            17002
          </a>
          <!-- Email -->
          <a
            href="mailto:ITIInfo@iti.gov.eg"
            class="flex items-center gap-2 font-sans text-sm transition-colors"
            style="color: rgba(255,255,255,0.65);"
            @mouseenter="(e) => ((e.currentTarget as HTMLElement).style.color = '#ffffff')"
            @mouseleave="(e) => ((e.currentTarget as HTMLElement).style.color = 'rgba(255,255,255,0.65)')"
          >
            <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5 shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.75" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
            </svg>
            ITIInfo@iti.gov.eg
          </a>
        </div>

        <!-- Social icons -->
        <div class="flex items-center gap-2 mt-1">
          <!-- Facebook -->
          <a href="https://www.facebook.com/ITI.Egypt" target="_blank" rel="noopener noreferrer" aria-label="Facebook" class="w-8 h-8 rounded flex items-center justify-center transition-colors" style="background-color: rgba(255,255,255,0.08);" @mouseenter="(e) => ((e.currentTarget as HTMLElement).style.backgroundColor = 'rgba(255,255,255,0.15)')" @mouseleave="(e) => ((e.currentTarget as HTMLElement).style.backgroundColor = 'rgba(255,255,255,0.08)')">
            <svg class="w-3.5 h-3.5 text-white" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
          </a>
          <!-- LinkedIn -->
          <a href="https://www.linkedin.com/company/iti-egypt" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn" class="w-8 h-8 rounded flex items-center justify-center transition-colors" style="background-color: rgba(255,255,255,0.08);" @mouseenter="(e) => ((e.currentTarget as HTMLElement).style.backgroundColor = 'rgba(255,255,255,0.15)')" @mouseleave="(e) => ((e.currentTarget as HTMLElement).style.backgroundColor = 'rgba(255,255,255,0.08)')">
            <svg class="w-3.5 h-3.5 text-white" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
          </a>
          <!-- YouTube -->
          <a href="https://www.youtube.com/@ITI_Egypt" target="_blank" rel="noopener noreferrer" aria-label="YouTube" class="w-8 h-8 rounded flex items-center justify-center transition-colors" style="background-color: rgba(255,255,255,0.08);" @mouseenter="(e) => ((e.currentTarget as HTMLElement).style.backgroundColor = 'rgba(255,255,255,0.15)')" @mouseleave="(e) => ((e.currentTarget as HTMLElement).style.backgroundColor = 'rgba(255,255,255,0.08)')">
            <svg class="w-3.5 h-3.5 text-white" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path d="M23.498 6.186a3.016 3.016 0 00-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 00.502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 002.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 002.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>
          </a>
          <!-- X / Twitter -->
          <a href="https://x.com/ITI_Egypt" target="_blank" rel="noopener noreferrer" aria-label="X (Twitter)" class="w-8 h-8 rounded flex items-center justify-center transition-colors" style="background-color: rgba(255,255,255,0.08);" @mouseenter="(e) => ((e.currentTarget as HTMLElement).style.backgroundColor = 'rgba(255,255,255,0.15)')" @mouseleave="(e) => ((e.currentTarget as HTMLElement).style.backgroundColor = 'rgba(255,255,255,0.08)')">
            <svg class="w-3.5 h-3.5 text-white" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>
          </a>
        </div>
      </div>
    </div>

    <!-- Copyright bar -->
    <div style="border-top: 1px solid rgba(255,255,255,0.06);">
      <div class="max-w-content mx-auto px-8 py-4 flex items-center justify-between flex-wrap gap-2">
        <p class="font-sans text-[12px]" style="color: rgba(255,255,255,0.35);">
          Copyright &copy;{{ currentYear }} All Rights Reserved. Information Technology Institute (ITI).
        </p>
        <div class="flex items-center gap-4">
          <a
            href="https://www.iti.gov.eg/en/terms"
            target="_blank"
            rel="noopener noreferrer"
            class="font-sans text-[12px] transition-colors"
            style="color: rgba(255,255,255,0.35);"
            @mouseenter="(e) => ((e.currentTarget as HTMLElement).style.color = 'rgba(255,255,255,0.7)')"
            @mouseleave="(e) => ((e.currentTarget as HTMLElement).style.color = 'rgba(255,255,255,0.35)')"
          >
            Terms of Use
          </a>
          <span style="color: rgba(255,255,255,0.2);">·</span>
          <a
            href="https://www.iti.gov.eg/en/privacy"
            target="_blank"
            rel="noopener noreferrer"
            class="font-sans text-[12px] transition-colors"
            style="color: rgba(255,255,255,0.35);"
            @mouseenter="(e) => ((e.currentTarget as HTMLElement).style.color = 'rgba(255,255,255,0.7)')"
            @mouseleave="(e) => ((e.currentTarget as HTMLElement).style.color = 'rgba(255,255,255,0.35)')"
          >
            Privacy Policy
          </a>
        </div>
      </div>
    </div>

  </footer>
</template>
