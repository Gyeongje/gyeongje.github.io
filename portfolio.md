---
layout: page
title: Portfolio
subtitle: Research & Experience
permalink: /portfolio/
---

<div style="text-align: center; margin-bottom: 20px;">
  <a href="#" class="cv-download" onclick="generatePortfolioPDF(); return false;">
    <i class="fa fa-download"></i> Download Portfolio
  </a>
</div>

<div id="portfolio-content">

<!-- ==================== PROJECTS ==================== -->
<div class="pf-projects">
  <h2 class="pf-projects__title"><i class="fa fa-flask"></i> Projects</h2>

  <!-- ===== macOS BT ===== -->
  <div class="pf-project" id="macos-bt">
    <div class="pf-project__header">
      <span class="pf-project__org" data-en="NSR" data-ko="국가보안기술연구소">국가보안기술연구소</span>
      <h3 class="pf-project__name" data-en="🍎 macOS Kernel Bluetooth Chipset Security Research" data-ko="🍎 macOS 커널 블루투스 칩셋 보안 연구">🍎 macOS 커널 블루투스 칩셋 보안 연구</h3>
      <span class="pf-project__period">2026.02 ~ 2026.11</span>
    </div>
    <p class="pf-project__desc"
       data-en="Research on the Broadcom Bluetooth chipset firmware shipped in every MacBook, analyzing and bypassing the security mitigation applied to the chipset."
       data-ko="모든 MacBook에 탑재되는 Broadcom 블루투스 칩셋 펌웨어를 대상으로, 칩셋에 적용된 보안 Mitigation 분석 및 우회 연구를 진행했습니다.">
    모든 MacBook에 탑재되는 Broadcom 블루투스 칩셋 펌웨어를 대상으로, 칩셋에 적용된 보안 Mitigation 분석 및 우회 연구를 진행했습니다.
    </p>
    <div class="pf-project__tags">
      <span class="pf-tag">macOS Kernel</span><span class="pf-tag">Bluetooth</span><span class="pf-tag">Broadcom</span><span class="pf-tag">Firmware</span><span class="pf-tag">Mitigation Bypass</span>
    </div>
  </div>

  <!-- ===== MS Exchange Server ===== -->
  <div class="pf-project" id="ms-exchange">
    <div class="pf-project__header">
      <span class="pf-project__org" data-en="Intelligence Agency" data-ko="정보기관">정보기관</span>
      <h3 class="pf-project__name" data-en="📧 MS Exchange Server Vulnerability Research" data-ko="📧 MS Exchange Server 취약점 연구">📧 MS Exchange Server 취약점 연구</h3>
      <span class="pf-project__period">2026.02 ~ 2026.12</span>
    </div>
    <p class="pf-project__desc"
       data-en="Ongoing 0-day vulnerability research on Microsoft Exchange Server, an on-premise enterprise mail server."
       data-ko="온프레미스 엔터프라이즈 메일 서버인 Microsoft Exchange Server를 대상으로, 0-day 취약점 연구를 진행 중입니다.">
    온프레미스 엔터프라이즈 메일 서버인 Microsoft Exchange Server를 대상으로, 0-day 취약점 연구를 진행 중입니다.
    </p>
    <div class="pf-project__tags">
      <span class="pf-tag">MS Exchange</span><span class="pf-tag">On-Premise</span><span class="pf-tag">Enterprise</span><span class="pf-tag">0-day</span>
    </div>
  </div>

  <!-- ===== Windows Kernel LPE + LLM/MCP ===== -->
  <div class="pf-project" id="windows-lpe">
    <div class="pf-project__header">
      <span class="pf-project__org" data-en="Intelligence Agency" data-ko="정보기관">정보기관</span>
      <h3 class="pf-project__name" data-en="🪟 Windows Kernel LPE & LLM/MCP Automation" data-ko="🪟 Windows Kernel LPE 및 LLM/MCP 자동화 연구">🪟 Windows Kernel LPE 및 LLM/MCP 자동화 연구</h3>
      <span class="pf-project__period">2025.04 ~ 2025.12</span>
    </div>
    <p class="pf-project__desc"
       data-en="Research on the Windows kernel covering 1-day analysis and local privilege escalation (LPE) exploits, plus an LLM agent (MCP) pipeline on Hyper-V that automates vulnerability analysis. A new vulnerability found along the way was reported to MSRC (CVE-2026-122704)."
       data-ko="Windows 커널을 대상으로 1-day 취약점 분석 및 권한 상승(LPE) 익스플로잇 연구를 진행했고, Hyper-V 환경과 LLM 에이전트(MCP)를 연결한 취약점 분석 자동화 파이프라인을 개발했습니다. 연구 과정에서 신규 취약점을 발견해 MSRC에 제보했습니다(CVE-2026-122704).">
    Windows 커널을 대상으로 1-day 취약점 분석 및 권한 상승(LPE) 익스플로잇 연구를 진행했고, Hyper-V 환경과 LLM 에이전트(MCP)를 연결한 취약점 분석 자동화 파이프라인을 개발했습니다. 연구 과정에서 신규 취약점을 발견해 MSRC에 제보했습니다(CVE-2026-122704).
    </p>
    <div class="pf-project__tags">
      <span class="pf-tag">Windows Kernel</span><span class="pf-tag">LPE</span><span class="pf-tag">LLM Agent</span><span class="pf-tag">MCP</span><span class="pf-tag">Hyper-V</span><span class="pf-tag">MSRC</span><span class="pf-tag">CVE-2026-122704</span>
    </div>
  </div>

  <!-- ===== Android Kernel MTE ===== -->
  <div class="pf-project" id="android-mte">
    <div class="pf-project__header">
      <span class="pf-project__org" data-en="Samsung Electronics" data-ko="삼성전자">삼성전자</span>
      <h3 class="pf-project__name" data-en="🤖 Android Kernel MTE Bypass Research" data-ko="🤖 Android Kernel MTE Bypass 연구">🤖 Android Kernel MTE Bypass 연구</h3>
      <span class="pf-project__period">2025.08 ~ 2026.03</span>
    </div>
    <p class="pf-project__desc"
       data-en="Research on MTE (Memory Tagging Extension)-enabled Android kernels, analyzing MTE bypass potential and designing a matching defense."
       data-ko="MTE(Memory Tagging Extension)가 적용된 Android 커널을 대상으로, MTE 우회 가능성 분석 및 방어 기법 연구를 진행했습니다.">
    MTE(Memory Tagging Extension)가 적용된 Android 커널을 대상으로, MTE 우회 가능성 분석 및 방어 기법 연구를 진행했습니다.
    </p>
    <div class="pf-project__tags">
      <span class="pf-tag">Android Kernel</span><span class="pf-tag">MTE</span><span class="pf-tag">Bypass</span><span class="pf-tag">Pixel</span><span class="pf-tag">Root</span><span class="pf-tag">ROGuard</span>
    </div>
  </div>

  <!-- ===== Satellite OBC GMO ===== -->
  <div class="pf-project" id="gmo-ccsds">
    <span id="gmo-paper"></span>
    <div class="pf-project__header">
      <span class="pf-project__org" data-en="GMO IERAE" data-ko="GMO IERAE">GMO IERAE</span>
      <h3 class="pf-project__name" data-en="🛰️ Satellite OBC Security Tooling" data-ko="🛰️ 위성 OBC 보안 도구 개발">🛰️ 위성 OBC 보안 도구 개발</h3>
      <span class="pf-project__period">2025.07 ~ 2026.03</span>
    </div>
    <p class="pf-project__desc"
       data-en="Under an MOU with GMO Internet (Japan), a one-month on-site engagement in Tokyo developing a security testing tool and a CCSDS-based satellite firewall for GomSpace and EnduroSat satellite OBCs (On-Board Computers). Submitted to Computers &amp; Security (SCI) and demoed at DEFCON 33 Las Vegas and Bahrain."
       data-ko="일본 GMO Internet과의 MOU로 도쿄 사옥에서 1개월간 근무하며, GomSpace·EnduroSat 위성 OBC(온보드 컴퓨터)를 대상으로 보안 점검 도구와 CCSDS 기반 위성 Firewall을 개발했습니다. 결과는 SCI 논문(Computers &amp; Security)으로 투고하고 DEFCON 33 Las Vegas·Bahrain에서 시연했습니다.">
    일본 GMO Internet과의 MOU로 도쿄 사옥에서 1개월간 근무하며, GomSpace·EnduroSat 위성 OBC(온보드 컴퓨터)를 대상으로 보안 점검 도구와 CCSDS 기반 위성 Firewall을 개발했습니다. 결과는 SCI 논문(Computers &amp; Security)으로 투고하고 DEFCON 33 Las Vegas·Bahrain에서 시연했습니다.
    </p>
    <div class="pf-project__tags">
      <span class="pf-tag">GMO IERAE</span><span class="pf-tag">GomSpace</span><span class="pf-tag">EnduroSat</span><span class="pf-tag">OBC</span><span class="pf-tag">CCSDS</span><span class="pf-tag">Firewall</span><span class="pf-tag">DEFCON 33</span><span class="pf-tag">SCI</span><span class="pf-tag">Computers &amp; Security</span>
    </div>
  </div>

  <!-- ===== Satellite Signal & Commercial GS ===== -->
  <div class="pf-project" id="satellite-rx">
    <div class="pf-project__header">
      <span class="pf-project__org" data-en="Intelligence Agency" data-ko="정보기관">정보기관</span>
      <h3 class="pf-project__name" data-en="📡 Satellite Signal Reception & Commercial Ground Station Security" data-ko="📡 인공위성 신호 수신 및 상용 지상국 보안 연구">📡 인공위성 신호 수신 및 상용 지상국 보안 연구</h3>
      <span class="pf-project__period">2025.03 ~ 2025.12</span>
    </div>
    <p class="pf-project__desc"
       data-en="Under an MOU with a commercial ground-station operator, research on receiving live X- / S-band satellite signals, demodulating them and decoding the packets, and security testing of the operator's commercial ground-station systems."
       data-ko="상용 지상국 운영 기업과의 MOU로, 실제 운용 중인 인공위성 신호(X/S-band)를 수신해 디모듈레이션 후 패킷을 복호화하고, 상용 지상국 시스템 보안 점검 연구를 진행했습니다.">
    상용 지상국 운영 기업과의 MOU로, 실제 운용 중인 인공위성 신호(X/S-band)를 수신해 디모듈레이션 후 패킷을 복호화하고, 상용 지상국 시스템 보안 점검 연구를 진행했습니다.
    </p>
    <div class="pf-project__tags">
      <span class="pf-tag">Satellite</span><span class="pf-tag">Ground Station</span><span class="pf-tag">SDR</span><span class="pf-tag">USRP</span><span class="pf-tag">GNU Radio</span><span class="pf-tag">X-band</span><span class="pf-tag">S-band</span><span class="pf-tag">Earth Observation</span><span class="pf-tag">Commercial</span><span class="pf-tag">MOU</span>
    </div>
  </div>

  <!-- ===== Drone (DJI/PX4) ===== -->
  <div class="pf-project" id="drone-security">
    <div class="pf-project__header">
      <span class="pf-project__org" data-en="DAPA" data-ko="방위사업청">방위사업청</span>
      <h3 class="pf-project__name" data-en="🛩️ DJI / PX4 Drone Vulnerability Analysis" data-ko="🛩️ DJI / PX4 상용 드론 보안 연구">🛩️ DJI / PX4 상용 드론 보안 연구</h3>
      <span class="pf-project__period">2024.03 ~ 2024.12</span>
    </div>
    <p class="pf-project__desc"
       data-en="Research on commercial drones (DJI and PX4-based), analyzing their custom RF control protocols and RC control hijacking (drone neutralization)."
       data-ko="DJI 및 PX4 기반 상용 드론을 대상으로, 드론 커스텀 RF 통신 프로토콜 분석 및 조종 제어권 탈취(무력화) 연구를 진행했습니다.">
    DJI 및 PX4 기반 상용 드론을 대상으로, 드론 커스텀 RF 통신 프로토콜 분석 및 조종 제어권 탈취(무력화) 연구를 진행했습니다.
    </p>
    <div class="pf-project__tags">
      <span class="pf-tag">DJI</span><span class="pf-tag">PX4</span><span class="pf-tag">Drone</span><span class="pf-tag">RF</span><span class="pf-tag">Custom Protocol</span><span class="pf-tag">Embedded</span><span class="pf-tag">Firmware</span>
    </div>
  </div>

  <!-- ===== Commercial Radio RF ===== -->
  <div class="pf-project" id="radio-rf">
    <div class="pf-project__header">
      <span class="pf-project__org" data-en="ETRI" data-ko="ETRI">ETRI</span>
      <h3 class="pf-project__name" data-en="📻 Commercial Radio RF Security Research" data-ko="📻 상용 무전기 RF 보안 연구">📻 상용 무전기 RF 보안 연구</h3>
      <span class="pf-project__period">2025.03 ~ 2025.12</span>
    </div>
    <p class="pf-project__desc"
       data-en="Research on commercial walkie-talkies, analyzing their firmware and RF voice encryption; discovered an encryption vulnerability and successfully eavesdropped on voice communications."
       data-ko="상용 무전기를 대상으로, 펌웨어 및 RF 음성 암호화 분석 연구를 진행했고, 암호화 취약점을 발견하여 음성 도청까지 성공하였습니다.">
    상용 무전기를 대상으로, 펌웨어 및 RF 음성 암호화 분석 연구를 진행했고, 암호화 취약점을 발견하여 음성 도청까지 성공하였습니다.
    </p>
    <div class="pf-project__tags">
      <span class="pf-tag">Radio</span><span class="pf-tag">RF</span><span class="pf-tag">SDR</span><span class="pf-tag">Firmware</span><span class="pf-tag">Voice Decryption</span>
    </div>
  </div>

  <!-- ===== Open-Source Ground Station (TinyGS) ===== -->
  <div class="pf-project" id="ground-station">
    <div class="pf-project__header">
      <span class="pf-project__org" data-en="Intelligence Agency" data-ko="정보기관">정보기관</span>
      <h3 class="pf-project__name" data-en="📡 TinyGS Open-Source Ground Station Security Research" data-ko="📡 TinyGS 오픈소스 지상국 보안 연구">📡 TinyGS 오픈소스 지상국 보안 연구</h3>
      <span class="pf-project__period">2024.03 ~ 2024.12</span>
    </div>
    <p class="pf-project__desc"
       data-en="Research on TinyGS, an open-source satellite ground station with ~8,500 users, covering RF eavesdropping, forged-signal transmission, and over-the-air RF fuzzing; published at CISC."
       data-ko="사용자 약 8,500명 규모의 오픈소스 위성 지상국 TinyGS를 대상으로, RF 도청·변조 신호 송신·Over-the-Air RF Fuzzing 보안 연구를 진행했고 정보보호학회(CISC)에 게재·발표했습니다.">
    사용자 약 8,500명 규모의 오픈소스 위성 지상국 TinyGS를 대상으로, RF 도청·변조 신호 송신·Over-the-Air RF Fuzzing 보안 연구를 진행했고 정보보호학회(CISC)에 게재·발표했습니다.
    </p>
    <div class="pf-project__tags">
      <span class="pf-tag">TinyGS</span><span class="pf-tag">ESP32</span><span class="pf-tag">LoRa</span><span class="pf-tag">SDR</span><span class="pf-tag">GNU Radio</span><span class="pf-tag">USRP</span><span class="pf-tag">OTA Fuzzing</span><span class="pf-tag">CISC</span>
    </div>
  </div>

  <!-- ===== HAYYIM SECURITY ===== -->
  <div class="pf-project" id="hayyim">
    <div class="pf-project__header">
      <span class="pf-project__org" data-en="HAYYIM SECURITY" data-ko="하임시큐리티">하임시큐리티</span>
      <h3 class="pf-project__name" data-en="🐛 Commercial Software Vulnerability Research" data-ko="🐛 상용 소프트웨어 취약점 연구">🐛 상용 소프트웨어 취약점 연구</h3>
      <span class="pf-project__period">2022.03 ~ 2023.12</span>
    </div>
    <span id="hayyim-office"></span><span id="hayyim-antivirus"></span><span id="hayyim-browser"></span><span id="hayyim-rdp"></span>
    <p class="pf-project__desc"
       data-en="At HAYYIM SECURITY, vulnerability research on commercial software.<br><br><strong>MS Office</strong> — fuzzer development and vulnerability research on document file parsing<br><strong>Antivirus</strong> — privilege escalation (LPE) research on an antivirus product<br><strong>Web Browser</strong> — vulnerability research on the browser renderer<br><strong>RDP</strong> — remote code execution (RCE) research on an open-source RDP client"
       data-ko="하임시큐리티에서 상용 소프트웨어를 대상으로 취약점 연구를 수행했습니다.<br><br><strong>MS Office</strong> — 문서 파일 파싱 대상 퍼징 도구 개발 및 취약점 연구<br><strong>Antivirus (백신)</strong> — 백신 제품 대상 권한 상승(LPE) 취약점 연구<br><strong>Web Browser</strong> — 브라우저 렌더러 취약점 연구<br><strong>RDP</strong> — 오픈소스 RDP 클라이언트 원격 코드 실행(RCE) 취약점 연구">
    하임시큐리티에서 상용 소프트웨어를 대상으로 취약점 연구를 수행했습니다.<br><br><strong>MS Office</strong> — 문서 파일 파싱 대상 퍼징 도구 개발 및 취약점 연구<br><strong>Antivirus (백신)</strong> — 백신 제품 대상 권한 상승(LPE) 취약점 연구<br><strong>Web Browser</strong> — 브라우저 렌더러 취약점 연구<br><strong>RDP</strong> — 오픈소스 RDP 클라이언트 원격 코드 실행(RCE) 취약점 연구
    </p>
    <div class="pf-project__tags">
      <span class="pf-tag">MS Office</span><span class="pf-tag">Browser</span><span class="pf-tag">Antivirus</span><span class="pf-tag">RDP</span><span class="pf-tag">Fuzzing</span><span class="pf-tag">LPE</span><span class="pf-tag">KISA</span><span class="pf-tag">KVE</span>
    </div>
  </div>

</div>

</div><!-- end #portfolio-content -->

<div class="about">
<div class="about__divider">*****</div>
<div class="about__text"><strong>Contact: ogj0824@gmail.com</strong></div>
</div>
