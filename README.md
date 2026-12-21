# my-mbti
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MBTI로 포켓몬 찾기</title>
  <style>
    :root {
      --ink: #22233a;
      --muted: #66677d;
      --paper: #fffdf8;
      --purple: #7565d8;
      --pink: #ff8eaa;
      --line: #e9e5f2;
      --shadow: 0 18px 50px rgba(49, 39, 94, .12);
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      padding: 34px 18px 54px;
      color: var(--ink);
      font-family: Pretendard, "Noto Sans KR", "Apple SD Gothic Neo", sans-serif;
      background: radial-gradient(circle at 12% 8%, #ffe1eb 0, transparent 28%),
                  radial-gradient(circle at 88% 16%, #dcd8ff 0, transparent 30%),
                  linear-gradient(145deg, #f6f4ff, #fff8f0 70%);
    }
    .wrap { width: min(820px, 100%); margin: 0 auto; }
    header { text-align: center; margin: 10px 0 28px; }
    .eyebrow {
      display: inline-block; padding: 7px 13px; border-radius: 999px;
      color: #5c4fba; background: #fff; font-size: 13px; font-weight: 800;
      letter-spacing: .04em; box-shadow: 0 5px 18px rgba(50, 40, 100, .07);
    }
    h1 { margin: 15px 0 10px; font-size: clamp(32px, 7vw, 52px); line-height: 1.12; letter-spacing: -.055em; }
    .subtitle { margin: 0; color: var(--muted); font-size: 16px; line-height: 1.7; }
    .panel {
      padding: clamp(20px, 5vw, 34px); background: rgba(255,255,255,.9);
      border: 1px solid rgba(255,255,255,.9); border-radius: 28px; box-shadow: var(--shadow);
    }
    .section-title { margin: 0 0 8px; font-size: 23px; letter-spacing: -.035em; }
    .helper { margin: 0 0 22px; color: var(--muted); line-height: 1.6; font-size: 14px; }
    .mbti-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 11px; }
    .type-btn {
      min-height: 58px; border: 1px solid var(--line); border-radius: 15px;
      background: #fff; color: var(--ink); font-size: 17px; font-weight: 850;
      cursor: pointer; transition: transform .16s, border-color .16s, background .16s, box-shadow .16s;
    }
    .type-btn:hover { transform: translateY(-2px); border-color: #bdb4f5; box-shadow: 0 8px 18px rgba(76, 63, 159, .1); }
    .type-btn:focus-visible, .reset-btn:focus-visible { outline: 3px solid #a99dff; outline-offset: 3px; }
    .type-btn.selected { color: #fff; border-color: var(--purple); background: linear-gradient(135deg, var(--purple), #9a75e8); }
    .result { display: none; margin-top: 22px; overflow: hidden; }
    .result.show { display: block; animation: rise .35s ease both; }
    @keyframes rise { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }
    .result-top {
      position: relative; padding: 28px 24px 24px; text-align: center;
      background: linear-gradient(135deg, #eeeaff, #ffe8ef);
      border-radius: 23px;
    }
    .chosen-type { display: inline-block; padding: 6px 12px; border-radius: 999px; background: #fff; color: #6555c2; font-size: 13px; font-weight: 900; }
    .pokemon-emoji { margin: 12px 0 4px; font-size: clamp(70px, 15vw, 104px); line-height: 1.15; }
    .pokemon-name { margin: 4px 0 8px; font-size: clamp(30px, 7vw, 42px); letter-spacing: -.05em; }
    .pokemon-tagline { margin: 0; color: #5f5b79; font-size: 15px; }
    .detail-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 13px; margin-top: 14px; }
    .detail-card { padding: 20px; border: 1px solid var(--line); border-radius: 19px; background: #fff; }
    .detail-card h3 { margin: 0 0 10px; font-size: 17px; }
    .detail-card p { margin: 0; color: #55566d; font-size: 14px; line-height: 1.8; white-space: pre-line; }
    .compat-type { display: inline-block; margin: 0 0 8px; padding: 6px 10px; border-radius: 9px; background: #f0edff; color: #6555c2; font-weight: 900; }
    .reset-wrap { text-align: center; margin-top: 20px; }
    .reset-btn {
      border: 0; padding: 14px 24px; border-radius: 999px; color: #fff;
      background: linear-gradient(135deg, #6f60d2, #9a76e7); font-size: 15px; font-weight: 850;
      cursor: pointer; box-shadow: 0 9px 20px rgba(111, 96, 210, .23);
    }
    .reset-btn:hover { filter: brightness(1.05); transform: translateY(-1px); }
    .notice { margin: 20px 8px 0; color: #77778a; text-align: center; font-size: 12px; line-height: 1.7; }
    @media (max-width: 540px) {
      body { padding: 22px 13px 38px; }
      .mbti-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 9px; }
      .detail-grid { grid-template-columns: 1fr; }
      .panel { border-radius: 22px; }
    }
  </style>
</head>
<body>
  <main class="wrap">
    <header>
      <span class="eyebrow">✨ 나와 닮은 포켓몬 찾기</span>
      <h1>MBTI로 포켓몬 찾기</h1>
      <p class="subtitle">내 성격과 찰떡인 포켓몬은 누구일까?<br>16가지 유형 중 하나를 골라 확인해 봐!</p>
    </header>

    <section class="panel" aria-labelledby="choose-title">
      <h2 class="section-title" id="choose-title">나의 MBTI를 선택해 줘</h2>
      <p class="helper">아래 버튼을 누르면 어울리는 포켓몬과 찰떡 궁합 유형을 보여줄게.</p>
      <div class="mbti-grid" id="mbtiGrid" aria-label="MBTI 유형 선택"></div>

      <section class="result" id="result" aria-live="polite" aria-atomic="true">
        <div class="result-top">
          <span class="chosen-type" id="chosenType"></span>
          <div class="pokemon-emoji" id="pokemonEmoji" aria-hidden="true"></div>
          <h2 class="pokemon-name" id="pokemonName"></h2>
          <p class="pokemon-tagline" id="pokemonTagline"></p>
        </div>
        <div class="detail-grid">
          <article class="detail-card">
            <h3>💡 이 포켓몬이 어울리는 이유</h3>
            <p id="reason"></p>
          </article>
          <article class="detail-card">
            <h3>💞 잘 맞는 유형</h3>
            <span class="compat-type" id="compatType"></span>
            <p id="compatReason"></p>
          </article>
        </div>
        <div class="reset-wrap">
          <button class="reset-btn" id="resetBtn" type="button">↩ 다시 고르기</button>
        </div>
      </section>
    </section>
    <p class="notice">※ 재미를 위한 성격 유형 콘텐츠야. MBTI는 사람을 단정하는 진단 도구가 아니며, 포켓몬 매칭은 성격 특징과 도감 설정을 바탕으로 한 팬 해석이야.<br>※ 설명은 도감 설정을 참고해 새롭게 요약한 문장으로, 공식 도감 문구를 그대로 인용한 것은 아니야.</p>
  </main>

  <script>
    // 각 유형의 포켓몬과 설명은 도감 설정을 참고한 창작형 매칭입니다.
    const pokemonByType = {
      ISTJ: {
        pokemon: '메타그로스', emoji: '🤖', tagline: '차분하고 빈틈없는 전략가',
        reason: '메타그로스는 네 개의 뇌를 활용해 복잡한 계산도 빠르게 해내는 포켓몬이야.\n체계적으로 분석하고 맡은 일을 끝까지 해내는 ISTJ의 꼼꼼함과 책임감이 닮았어.',
        match: 'ENFP', matchReason: 'ENFP의 자유로운 발상과 밝은 에너지가 ISTJ의 탄탄한 계획에 새로운 가능성을 더해 줄 수 있어.'
      },
      ISFJ: {
        pokemon: '다부니', emoji: '🩺', tagline: '다정하게 주변을 살피는 수호자',
        reason: '다부니는 뛰어난 청각과 촉각으로 주변의 작은 변화까지 알아차리는 포켓몬이야.\n상대의 상태를 세심하게 살피고 조용히 도움을 건네는 ISFJ의 배려심과 잘 어울려.',
        match: 'ESTP', matchReason: 'ESTP의 과감한 실행력이 ISFJ의 세심한 배려와 만나면 생각을 행동으로 옮기는 힘이 생겨.'
      },
      INFJ: {
        pokemon: '에브이', emoji: '🔮', tagline: '마음을 읽듯 흐름을 예측하는 통찰가',
        reason: '에브이는 주변의 미세한 공기 흐름을 감지해 상대의 움직임을 예측한다고 알려져 있어.\n겉으로 드러나지 않은 의미와 감정을 읽고 깊이 생각하는 INFJ의 모습과 닮았어.',
        match: 'ENTP', matchReason: 'ENTP의 재치 있는 질문과 새로운 관점이 INFJ의 깊은 통찰을 자극해 서로의 세계를 넓혀 줄 수 있어.'
      },
      INTJ: {
        pokemon: '후딘', emoji: '🥄', tagline: '지식과 전략으로 길을 찾는 설계자',
        reason: '후딘은 매우 높은 지능과 강력한 염동력을 지닌 포켓몬으로 묘사돼.\n정보를 모아 논리적으로 판단하고 효율적인 해법을 찾는 INTJ의 분석적인 면을 떠올리게 해.',
        match: 'ESFP', matchReason: 'ESFP의 즉흥성과 생동감은 INTJ가 미리 세운 계획에 즐거운 변수와 현장 감각을 더해 줘.'
      },
      ISTP: {
        pokemon: '개굴닌자', emoji: '🥷', tagline: '조용히 실력을 증명하는 기술자',
        reason: '개굴닌자는 물을 압축해 수리검처럼 만들고 민첩한 움직임으로 싸우는 포켓몬이야.\n말보다 직접 해보며 기술을 익히고, 상황에 맞춰 침착하게 움직이는 ISTP와 잘 맞아.',
        match: 'ENFJ', matchReason: 'ENFJ의 따뜻한 소통과 방향 제시가 ISTP의 실용적인 능력을 사람들과 연결해 줄 수 있어.'
      },
      ISFP: {
        pokemon: '님피아', emoji: '🎀', tagline: '부드러운 감성과 평화를 사랑하는 예술가',
        reason: '님피아는 리본처럼 생긴 촉수로 상대의 감정을 누그러뜨리고 다툼을 멈추게 해.\n섬세한 감수성과 온화한 방식으로 주변의 조화를 지키는 ISFP의 분위기와 닮았어.',
        match: 'ENTJ', matchReason: 'ENTJ의 추진력과 ISFP의 감각적인 시선이 만나면 아이디어를 현실로 만들면서도 사람과 분위기를 놓치지 않을 수 있어.'
      },
      INFP: {
        pokemon: '세레비', emoji: '🌿', tagline: '희망과 생명을 소중히 여기는 이상주의자',
        reason: '세레비는 숲과 깊은 인연을 맺고 시간을 넘어 나타나는 신비로운 포켓몬이야.\n더 나은 세상을 꿈꾸고 생명과 가치의 의미를 소중히 여기는 INFP의 이상과 어울려.',
        match: 'ESTJ', matchReason: 'ESTJ의 현실적인 실행력은 INFP의 소중한 가치와 꿈이 실제 행동으로 이어지도록 도와줄 수 있어.'
      },
      INTP: {
        pokemon: '폴리곤2', emoji: '💾', tagline: '호기심으로 작동 원리를 파헤치는 탐구자',
        reason: '폴리곤2는 인간의 기술로 만들어지고 인공지능을 더해 진화한 포켓몬이야.\n새로운 개념과 시스템의 원리를 탐구하며 질문을 멈추지 않는 INTP의 지적 호기심을 닮았어.',
        match: 'ESFJ', matchReason: 'ESFJ의 현실적인 배려와 소통 능력이 INTP의 아이디어를 사람들의 일상과 연결해 줄 수 있어.'
      },
      ESTP: {
        pokemon: '루카리오', emoji: '🥊', tagline: '기회를 포착해 바로 움직이는 행동파',
        reason: '루카리오는 파동을 감지해 상대의 감정과 움직임을 알아차릴 수 있다고 해.\n현장에서 빠르게 판단하고 몸으로 부딪치며 해결책을 찾는 ESTP의 민첩함과 잘 어울려.',
        match: 'ISFJ', matchReason: 'ISFJ의 세심한 관찰과 안정감이 ESTP의 빠른 추진에 균형을 더해 오래 가는 팀워크를 만들어 줘.'
      },
      ESFP: {
        pokemon: '피카츄', emoji: '⚡', tagline: '함께 있을 때 더 반짝이는 분위기 메이커',
        reason: '피카츄는 볼의 전기주머니에 전기를 모았다가 강력한 전격을 내보내는 포켓몬이야.\n밝은 에너지로 주변을 활기차게 만들고 지금 이 순간을 즐기는 ESFP의 매력이 떠올라.',
        match: 'INTJ', matchReason: 'INTJ의 계획성과 ESFP의 즉흥성이 서로의 빈틈을 채워, 큰 그림과 즐거운 실행을 함께 챙길 수 있어.'
      },
      ENFP: {
        pokemon: '망나뇽', emoji: '🐉', tagline: '따뜻한 마음으로 세상을 누비는 모험가',
        reason: '망나뇽은 넓은 바다를 건너 세계를 날아다니며 조난당한 이를 돕는 상냥한 포켓몬으로 알려져 있어.\n호기심과 낙관적인 에너지로 새로운 가능성을 찾고 사람을 돕는 ENFP와 잘 맞아.',
        match: 'ISTJ', matchReason: 'ISTJ의 꾸준함과 현실 감각이 ENFP의 넘치는 아이디어에 구조를 더해 멋진 결과로 이어지게 해.'
      },
      ENTP: {
        pokemon: '로토무', emoji: '👻', tagline: '엉뚱한 발상으로 판을 흔드는 발명가',
        reason: '로토무는 전자제품 안으로 들어가 기계를 움직이며 장난을 치는 독특한 포켓몬이야.\n기존의 방식에 질문을 던지고 색다른 가능성을 실험하는 ENTP의 재치와 닮았어.',
        match: 'INFJ', matchReason: 'INFJ의 깊이 있는 통찰이 ENTP의 아이디어에 의미와 방향을 더해 주고, ENTP는 새로운 관점으로 답해 줄 수 있어.'
      },
      ESTJ: {
        pokemon: '윈디', emoji: '🐕', tagline: '믿음직하게 앞장서는 리더',
        reason: '윈디는 용맹하고 기품 있는 모습과 빠른 달리기로 유명한 포켓몬이야.\n목표를 분명히 세우고 책임감 있게 앞장서며 주변을 이끄는 ESTJ의 추진력과 어울려.',
        match: 'INFP', matchReason: 'INFP의 가치 중심적인 시선은 ESTJ가 목표를 향해 달릴 때 사람과 의미를 함께 살피도록 도와줄 수 있어.'
      },
      ESFJ: {
        pokemon: '럭키', emoji: '🥚', tagline: '행복을 나누는 따뜻한 돌봄이',
        reason: '럭키는 영양이 풍부한 알을 소중히 품고 다니며 다친 이에게 나누어 주는 포켓몬이야.\n사람들과 조화를 이루고 주변을 챙기며 기쁨을 나누는 ESFJ의 다정함과 꼭 닮았어.',
        match: 'INTP', matchReason: 'INTP의 독특한 아이디어와 ESFJ의 사람 중심 감각이 만나면 새로운 생각을 실제로 유용하게 만들 수 있어.'
      },
      ENFJ: {
        pokemon: '라프라스', emoji: '🚢', tagline: '사람들을 안전하게 이끄는 공감형 리더',
        reason: '라프라스는 온순하고 영리하며 사람들을 등에 태워 바다를 건너게 해 주는 포켓몬이야.\n상대의 마음을 헤아리고 함께 나아갈 길을 만들어 주는 ENFJ의 리더십과 잘 어울려.',
        match: 'ISTP', matchReason: 'ISTP의 침착한 문제 해결 능력은 ENFJ의 사람 중심 리더십을 든든하게 뒷받침해 줄 수 있어.'
      },
      ENTJ: {
        pokemon: '마기라스', emoji: '🦖', tagline: '압도적인 힘으로 목표를 돌파하는 지휘관',
        reason: '마기라스는 산을 무너뜨릴 만큼 강력한 힘을 지닌 포켓몬으로 묘사돼.\n큰 목표를 향해 과감하게 결단하고 장애물을 돌파하는 ENTJ의 자신감과 추진력을 상징해.',
        match: 'ISFP', matchReason: 'ISFP의 섬세한 감각과 가치관이 ENTJ의 빠른 결정에 인간적인 균형과 새로운 영감을 더해 줄 수 있어.'
      }
    };

    const types = Object.keys(pokemonByType);
    const grid = document.getElementById('mbtiGrid');
    const result = document.getElementById('result');
    const resetBtn = document.getElementById('resetBtn');

    // 16개 버튼을 데이터에서 자동으로 만듭니다.
    types.forEach((type) => {
      const button = document.createElement('button');
      button.type = 'button';
      button.className = 'type-btn';
      button.textContent = type;
      button.setAttribute('aria-label', type + ' 유형 선택');
      button.addEventListener('click', () => showResult(type, button));
      grid.appendChild(button);
    });

    function showResult(type, selectedButton) {
      const data = pokemonByType[type];
      document.querySelectorAll('.type-btn').forEach((button) => {
        button.classList.remove('selected');
        button.setAttribute('aria-pressed', 'false');
      });
      selectedButton.classList.add('selected');
      selectedButton.setAttribute('aria-pressed', 'true');

      document.getElementById('chosenType').textContent = type + ' 유형의 포켓몬';
      document.getElementById('pokemonEmoji').textContent = data.emoji;
      document.getElementById('pokemonName').textContent = data.pokemon;
      document.getElementById('pokemonTagline').textContent = data.tagline;
      document.getElementById('reason').textContent = data.reason;
      document.getElementById('compatType').textContent = data.match;
      document.getElementById('compatReason').textContent = data.matchReason;
      result.classList.add('show');
      result.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
    }

    resetBtn.addEventListener('click', () => {
      result.classList.remove('show');
      document.querySelectorAll('.type-btn').forEach((button) => {
        button.classList.remove('selected');
        button.setAttribute('aria-pressed', 'false');
      });
      document.getElementById('choose-title').scrollIntoView({ behavior: 'smooth', block: 'center' });
    });
  </script>
</body>
</html>
