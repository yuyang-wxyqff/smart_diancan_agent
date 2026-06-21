<template>
  <div id="login-page">
    <div class="left-panel">
      <div class="logo">
        <svg viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2">
          <path d="M12 2L15 9H9L12 2Z" />
          <path d="M12 22L9 15H15L12 22Z" />
          <path d="M2 12L9 9V15L2 12Z" />
          <path d="M22 12L15 15V9L22 12Z" />
        </svg>
        <span>智能点餐Agent</span>
      </div>
      <div class="characters-wrapper">
        <div class="characters-scene" id="characters-scene">
          <div class="character char-purple" ref="charPurple">
            <div class="eyes" ref="purpleEyes" style="left: 45px; top: 40px; gap: 28px">
              <div class="eyeball" ref="purpleEyeL" style="width: 18px; height: 18px">
                <div class="pupil" ref="purplePupilL" style="width: 7px; height: 7px"></div>
              </div>
              <div class="eyeball" ref="purpleEyeR" style="width: 18px; height: 18px">
                <div class="pupil" ref="purplePupilR" style="width: 7px; height: 7px"></div>
              </div>
            </div>
          </div>
          <div class="character char-black" ref="charBlack">
            <div class="eyes" ref="blackEyes" style="left: 26px; top: 32px; gap: 20px">
              <div class="eyeball" ref="blackEyeL" style="width: 16px; height: 16px">
                <div class="pupil" ref="blackPupilL" style="width: 6px; height: 6px"></div>
              </div>
              <div class="eyeball" ref="blackEyeR" style="width: 16px; height: 16px">
                <div class="pupil" ref="blackPupilR" style="width: 6px; height: 6px"></div>
              </div>
            </div>
          </div>
          <div class="character char-orange" ref="charOrange">
            <div class="eyes" ref="orangeEyes" style="left: 82px; top: 90px; gap: 28px">
              <div class="bare-pupil" ref="orangePupilL"></div>
              <div class="bare-pupil" ref="orangePupilR"></div>
            </div>
            <div class="orange-mouth" ref="orangeMouth" style="left: 90px; top: 120px"></div>
          </div>
          <div class="character char-yellow" ref="charYellow">
            <div class="eyes" ref="yellowEyes" style="left: 52px; top: 40px; gap: 20px">
              <div class="bare-pupil" ref="yellowPupilL"></div>
              <div class="bare-pupil" ref="yellowPupilR"></div>
            </div>
            <div class="yellow-mouth" ref="yellowMouth" style="left: 40px; top: 88px"></div>
          </div>
        </div>
      </div>
      <div class="footer-links">
        <a href="#">隐私政策</a>
        <a href="#">服务条款</a>
        <a href="#">联系我们</a>
      </div>
    </div>

    <div class="right-panel">
      <div class="form-container">
        <div class="sparkle-icon">
          <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M12 2L13.5 9H10.5L12 2Z" fill="#1a1a2e" />
            <path d="M12 22L10.5 15H13.5L12 22Z" fill="#1a1a2e" />
            <path d="M2 12L9 10.5V13.5L2 12Z" fill="#1a1a2e" />
            <path d="M22 12L15 13.5V10.5L22 12Z" fill="#1a1a2e" />
          </svg>
        </div>
        <div class="form-header">
          <h1>欢迎回来！</h1>
          <p>请输入您的登录信息</p>
        </div>

        <form id="login-form" @submit.prevent="handleLogin">
          <div class="form-group">
            <label ref="usernameLabel" for="username">用户名</label>
            <div class="input-wrapper">
              <input type="text" id="username" ref="usernameInput" v-model="loginForm.username"
                placeholder="请输入用户名" autocomplete="off"
                @focus="onUsernameFocus" @blur="onUsernameBlur" @input="updateCharacters" />
            </div>
          </div>

          <div class="form-group">
            <label ref="passwordLabel" for="password">密码</label>
            <div class="input-wrapper">
              <input :type="showPassword ? 'text' : 'password'" id="password" ref="passwordInput"
                v-model="loginForm.password" placeholder="········"
                @focus="onPasswordFocus" @blur="onPasswordBlur" @input="updateCharacters" />
              <button type="button" class="toggle-password" @click="togglePassword">
                <svg v-show="!showPassword" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                  stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path>
                  <circle cx="12" cy="12" r="3"></circle>
                </svg>
                <svg v-show="showPassword" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                  stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"></path>
                  <line x1="1" y1="1" x2="23" y2="23"></line>
                </svg>
              </button>
            </div>
          </div>

          <div class="form-options">
            <label class="remember-me">
              <input type="checkbox" checked /> 记住我
            </label>
            <a href="#" class="forgot-link">忘记密码？</a>
          </div>

          <div class="error-msg" ref="errorMsg"></div>

          <button type="submit" class="btn-login" ref="btnLogin" :disabled="loading">
            <span class="btn-text">{{ loading ? '登录中...' : '登 录' }}</span>
          </button>
        </form>

        <button class="btn-google" @click="googleLogin">
          <img class="google-icon" src="data:image/svg+xml,%3Csvg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 48 48%22%3E%3Cpath fill=%22%23EA4335%22 d=%22M24 9.5c3.54 0 6.71 1.22 9.21 3.6l6.85-6.85C35.9 2.38 30.47 0 24 0 14.62 0 6.51 5.38 2.56 13.22l7.98 6.19C12.43 13.72 17.74 9.5 24 9.5z%22/%3E%3Cpath fill=%22%234285F4%22 d=%22M46.98 24.55c0-1.57-.15-3.09-.38-4.55H24v9.02h12.94c-.58 2.96-2.26 5.48-4.78 7.18l7.73 6c4.51-4.18 7.09-10.36 7.09-17.65z%22/%3E%3Cpath fill=%22%23FBBC05%22 d=%22M10.53 28.59c-.48-1.45-.76-2.96-.76-4.59s.27-3.14.76-4.59l-7.98-6.19C.81 17.17 0 20.47 0 24s.81 6.83 2.55 9.78l7.98-6.19z%22/%3E%3Cpath fill=%22%2334A853%22 d=%22M24 48c6.48 0 11.93-2.13 15.89-5.81l-7.73-6c-2.15 1.45-4.92 2.3-8.16 2.3-6.26 0-11.57-4.22-13.47-9.91l-7.98 6.19C6.51 42.62 14.62 48 24 48z%22/%3E%3Cpath fill=%22none%22 d=%22M0 0h48v48H0z%22/%3E%3C/svg%3E" />
          <span class="btn-text">使用 Google 登录</span>
          <div class="btn-hover-content"><span>Google</span></div>
        </button>

        <div class="signup-link">
          还没有账号？ <a href="#">立即注册</a>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, reactive, onMounted, onUnmounted, nextTick } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'

export default {
  name: 'Login',
  setup() {
    const router = useRouter()
    const loginForm = reactive({ username: '', password: '' })
    const loading = ref(false)
    const showPassword = ref(false)

    const isLoginError = ref(false)
    const isTyping = ref(false)
    const isLookingAtEachOther = ref(false)
    const isPurpleBlinking = ref(false)
    const isBlackBlinking = ref(false)
    const isPurplePeeking = ref(false)
    const isPasswordFocused = ref(false)

    let mouseX = 0, mouseY = 0
    let typingTimer = null
    let errorRecoverTimer = null

    const charPurple = ref(null), charBlack = ref(null), charOrange = ref(null), charYellow = ref(null)
    const purpleEyes = ref(null), purpleEyeL = ref(null), purpleEyeR = ref(null)
    const purplePupilL = ref(null), purplePupilR = ref(null)
    const blackEyes = ref(null), blackEyeL = ref(null), blackEyeR = ref(null)
    const blackPupilL = ref(null), blackPupilR = ref(null)
    const orangeEyes = ref(null), orangePupilL = ref(null), orangePupilR = ref(null)
    const orangeMouth = ref(null)
    const yellowEyes = ref(null), yellowPupilL = ref(null), yellowPupilR = ref(null)
    const yellowMouth = ref(null)
    const usernameInput = ref(null), passwordInput = ref(null)
    const usernameLabel = ref(null), passwordLabel = ref(null)
    const errorMsg = ref(null), btnLogin = ref(null)

    const el = (r) => r.value

    function calcPosition(domEl) {
      if (!domEl) return { faceX: 0, faceY: 0, bodySkew: 0 }
      const rect = domEl.getBoundingClientRect()
      const cx = rect.left + rect.width / 2
      const cy = rect.top + rect.height / 3
      const dx = mouseX - cx
      const dy = mouseY - cy
      const faceX = Math.max(-15, Math.min(15, dx / 20))
      const faceY = Math.max(-10, Math.min(10, dy / 30))
      const bodySkew = Math.max(-6, Math.min(6, -dx / 120))
      return { faceX, faceY, bodySkew }
    }

    function calcPupilOffset(domEl, maxDist) {
      if (!domEl) return { x: 0, y: 0 }
      const rect = domEl.getBoundingClientRect()
      const cx = rect.left + rect.width / 2
      const cy = rect.top + rect.height / 2
      const dx = mouseX - cx
      const dy = mouseY - cy
      const dist = Math.min(Math.sqrt(dx * dx + dy * dy), maxDist)
      const angle = Math.atan2(dy, dx)
      return { x: Math.cos(angle) * dist, y: Math.sin(angle) * dist }
    }

    function updateCharacters() {
      const purple = el(charPurple), black = el(charBlack)
      const orange = el(charOrange), yellow = el(charYellow)
      const purplePos = calcPosition(purple)
      const blackPos = calcPosition(black)
      const orangePos = calcPosition(orange)
      const yellowPos = calcPosition(yellow)
      const pwdLen = loginForm.password.length
      const isShowingPwd = pwdLen > 0 && showPassword.value
      const isLookingAway = isPasswordFocused.value && !showPassword.value

      if (purple) {
        if (isShowingPwd) {
          purple.style.transform = 'skewX(0deg)'; purple.style.height = '370px'
        } else if (isLookingAway) {
          purple.style.transform = 'skewX(-14deg) translateX(-20px)'; purple.style.height = '410px'
        } else if (isTyping.value) {
          purple.style.transform = 'skewX(' + ((purplePos.bodySkew || 0) - 12) + 'deg) translateX(40px)'
          purple.style.height = '410px'
        } else {
          purple.style.transform = 'skewX(' + purplePos.bodySkew + 'deg)'; purple.style.height = '370px'
        }
      }

      const pEyes = el(purpleEyes), pEL = el(purpleEyeL), pER = el(purpleEyeR)
      const pPL = el(purplePupilL), pPR = el(purplePupilR)
      if (pEL) pEL.style.height = isPurpleBlinking.value ? '2px' : '18px'
      if (pER) pER.style.height = isPurpleBlinking.value ? '2px' : '18px'

      if (isLoginError.value) {
        if (pEyes) { pEyes.style.left = '30px'; pEyes.style.top = '55px' }
        if (pPL) pPL.style.transform = 'translate(-3px, 4px)'
        if (pPR) pPR.style.transform = 'translate(-3px, 4px)'
      } else if (isLookingAway) {
        if (pEyes) { pEyes.style.left = '20px'; pEyes.style.top = '25px' }
        if (pPL) pPL.style.transform = 'translate(-5px, -5px)'
        if (pPR) pPR.style.transform = 'translate(-5px, -5px)'
      } else if (isShowingPwd) {
        if (pEyes) { pEyes.style.left = '20px'; pEyes.style.top = '35px' }
        const px = isPurplePeeking.value ? 4 : -4
        const py = isPurplePeeking.value ? 5 : -4
        if (pPL) pPL.style.transform = 'translate(' + px + 'px, ' + py + 'px)'
        if (pPR) pPR.style.transform = 'translate(' + px + 'px, ' + py + 'px)'
      } else if (isLookingAtEachOther.value) {
        if (pEyes) { pEyes.style.left = '55px'; pEyes.style.top = '65px' }
        if (pPL) pPL.style.transform = 'translate(3px, 4px)'
        if (pPR) pPR.style.transform = 'translate(3px, 4px)'
      } else {
        if (pEyes) { pEyes.style.left = 45 + purplePos.faceX + 'px'; pEyes.style.top = 40 + purplePos.faceY + 'px' }
        const po = calcPupilOffset(pEL, 5)
        if (pPL) pPL.style.transform = 'translate(' + po.x + 'px, ' + po.y + 'px)'
        if (pPR) pPR.style.transform = 'translate(' + po.x + 'px, ' + po.y + 'px)'
      }

      if (black) {
        if (isShowingPwd) { black.style.transform = 'skewX(0deg)' }
        else if (isLookingAway) { black.style.transform = 'skewX(12deg) translateX(-10px)' }
        else if (isLookingAtEachOther.value) {
          black.style.transform = 'skewX(' + ((blackPos.bodySkew || 0) * 1.5 + 10) + 'deg) translateX(20px)'
        } else if (isTyping.value) {
          black.style.transform = 'skewX(' + ((blackPos.bodySkew || 0) * 1.5) + 'deg)'
        } else { black.style.transform = 'skewX(' + blackPos.bodySkew + 'deg)' }
      }

      const bEyes = el(blackEyes), bEL = el(blackEyeL), bER = el(blackEyeR)
      const bPL = el(blackPupilL), bPR = el(blackPupilR)
      if (bEL) bEL.style.height = isBlackBlinking.value ? '2px' : '16px'
      if (bER) bER.style.height = isBlackBlinking.value ? '2px' : '16px'

      if (isLoginError.value) {
        if (bEyes) { bEyes.style.left = '15px'; bEyes.style.top = '40px' }
        if (bPL) bPL.style.transform = 'translate(-3px, 4px)'
        if (bPR) bPR.style.transform = 'translate(-3px, 4px)'
      } else if (isLookingAway) {
        if (bEyes) { bEyes.style.left = '10px'; bEyes.style.top = '20px' }
        if (bPL) bPL.style.transform = 'translate(-4px, -5px)'
        if (bPR) bPR.style.transform = 'translate(-4px, -5px)'
      } else if (isShowingPwd) {
        if (bEyes) { bEyes.style.left = '10px'; bEyes.style.top = '28px' }
        if (bPL) bPL.style.transform = 'translate(-4px, -4px)'
        if (bPR) bPR.style.transform = 'translate(-4px, -4px)'
      } else if (isLookingAtEachOther.value) {
        if (bEyes) { bEyes.style.left = '32px'; bEyes.style.top = '12px' }
        if (bPL) bPL.style.transform = 'translate(0px, -4px)'
        if (bPR) bPR.style.transform = 'translate(0px, -4px)'
      } else {
        if (bEyes) { bEyes.style.left = 26 + blackPos.faceX + 'px'; bEyes.style.top = 32 + blackPos.faceY + 'px' }
        const bo = calcPupilOffset(bEL, 5)
        if (bPL) bPL.style.transform = 'translate(' + bo.x + 'px, ' + bo.y + 'px)'
        if (bPR) bPR.style.transform = 'translate(' + bo.x + 'px, ' + bo.y + 'px)'
      }

      if (orange) {
        if (isLoginError.value) { orange.style.transform = 'skewX(5deg) translateX(25px)' }
        else if (isShowingPwd) { orange.style.transform = 'skewX(10deg) translateX(80px)' }
        else if (isLookingAtEachOther.value) {
          orange.style.transform = 'skewX(' + ((orangePos.bodySkew || 0) * 1.2) + 'deg) translateX(55px)'
        } else if (isLookingAway) {
          orange.style.transform = 'skewX(' + ((orangePos.bodySkew || 0) * 0.8 - 6) + 'deg) translateX(-10px)'
        } else { orange.style.transform = 'skewX(' + orangePos.bodySkew + 'deg)' }
      }

      const oEyes = el(orangeEyes), oPL = el(orangePupilL), oPR = el(orangePupilR)
      if (isLoginError.value) {
        if (oEyes) { oEyes.style.left = '62px'; oEyes.style.top = '100px' }
        if (oPL) oPL.style.transform = 'translate(-3px, 4px)'
        if (oPR) oPR.style.transform = 'translate(-3px, 4px)'
      } else if (isShowingPwd) {
        if (oEyes) { oEyes.style.left = '55px'; oEyes.style.top = '102px' }
        if (oPL) oPL.style.transform = 'translate(4px, -2px)'
        if (oPR) oPR.style.transform = 'translate(4px, -2px)'
      } else if (isLookingAtEachOther.value) {
        if (oEyes) { oEyes.style.left = '102px'; oEyes.style.top = '68px' }
        if (oPL) oPL.style.transform = 'translate(5px, -4px)'
        if (oPR) oPR.style.transform = 'translate(5px, -4px)'
      } else if (isLookingAway) {
        if (oEyes) { oEyes.style.left = '72px'; oEyes.style.top = '85px' }
        if (oPL) oPL.style.transform = 'translate(-5px, -4px)'
        if (oPR) oPR.style.transform = 'translate(-5px, -4px)'
      } else {
        if (oEyes) { oEyes.style.left = 82 + orangePos.faceX + 'px'; oEyes.style.top = 90 + orangePos.faceY + 'px' }
        const oo = calcPupilOffset(oPL, 5)
        if (oPL) oPL.style.transform = 'translate(' + oo.x + 'px, ' + oo.y + 'px)'
        if (oPR) oPR.style.transform = 'translate(' + oo.x + 'px, ' + oo.y + 'px)'
      }

      if (yellow) { yellow.style.transform = 'skewX(' + yellowPos.bodySkew + 'deg)' }

      const yEyes = el(yellowEyes), yPL = el(yellowPupilL), yPR = el(yellowPupilR)
      const yMouth = el(yellowMouth)
      if (isLoginError.value) {
        if (yEyes) { yEyes.style.left = '40px'; yEyes.style.top = '55px' }
        if (yPL) yPL.style.transform = 'translate(-3px, 4px)'
        if (yPR) yPR.style.transform = 'translate(-3px, 4px)'
        if (yMouth) { yMouth.style.left = '30px'; yMouth.style.top = '92px'; yMouth.style.transform = 'rotate(-8deg)' }
      } else if (isLookingAway) {
        if (yEyes) { yEyes.style.left = '20px'; yEyes.style.top = '30px' }
        if (yPL) yPL.style.transform = 'translate(-5px, -5px)'
        if (yPR) yPR.style.transform = 'translate(-5px, -5px)'
        if (yMouth) { yMouth.style.left = '15px'; yMouth.style.top = '78px'; yMouth.style.transform = 'rotate(0deg)' }
      } else if (isShowingPwd) {
        if (yEyes) { yEyes.style.left = '20px'; yEyes.style.top = '35px' }
        if (yPL) yPL.style.transform = 'translate(-5px, -4px)'
        if (yPR) yPR.style.transform = 'translate(-5px, -4px)'
        if (yMouth) { yMouth.style.left = '10px'; yMouth.style.top = '88px'; yMouth.style.transform = 'rotate(0deg)' }
      } else {
        if (yEyes) { yEyes.style.left = 52 + yellowPos.faceX + 'px'; yEyes.style.top = 40 + yellowPos.faceY + 'px' }
        const yo = calcPupilOffset(yPL, 5)
        if (yPL) yPL.style.transform = 'translate(' + yo.x + 'px, ' + yo.y + 'px)'
        if (yPR) yPR.style.transform = 'translate(' + yo.x + 'px, ' + yo.y + 'px)'
        if (yMouth) { yMouth.style.left = 40 + yellowPos.faceX + 'px'; yMouth.style.top = 88 + yellowPos.faceY + 'px'; yMouth.style.transform = 'rotate(0deg)' }
      }
    }

    function togglePassword() {
      showPassword.value = !showPassword.value
      updateCharacters()
      if (showPassword.value) schedulePeek()
    }

    function onMouseMove(e) {
      mouseX = e.clientX; mouseY = e.clientY
      if (!isTyping.value && !isLoginError.value) updateCharacters()
    }

    function setTyping(typing) {
      isTyping.value = typing
      if (typing) {
        isLookingAtEachOther.value = true
        clearTimeout(typingTimer)
        typingTimer = setTimeout(() => { isLookingAtEachOther.value = false; updateCharacters() }, 800)
      } else { isLookingAtEachOther.value = false }
      updateCharacters()
    }

    function onUsernameFocus() { setTyping(true) }
    function onUsernameBlur() { setTyping(false) }
    function onPasswordFocus() { isPasswordFocused.value = true; updateCharacters() }
    function onPasswordBlur() { isPasswordFocused.value = false; updateCharacters() }

    let blinkPurpleTimer = null, blinkBlackTimer = null
    function scheduleBlinkPurple() {
      blinkPurpleTimer = setTimeout(() => {
        isPurpleBlinking.value = true; updateCharacters()
        setTimeout(() => { isPurpleBlinking.value = false; updateCharacters(); scheduleBlinkPurple() }, 150)
      }, Math.random() * 4000 + 3000)
    }
    function scheduleBlinkBlack() {
      blinkBlackTimer = setTimeout(() => {
        isBlackBlinking.value = true; updateCharacters()
        setTimeout(() => { isBlackBlinking.value = false; updateCharacters(); scheduleBlinkBlack() }, 150)
      }, Math.random() * 4000 + 3000)
    }

    let peekTimer = null
    function schedulePeek() {
      if (loginForm.password.length > 0 && showPassword.value) {
        peekTimer = setTimeout(() => {
          if (loginForm.password.length > 0 && showPassword.value) {
            isPurplePeeking.value = true; updateCharacters()
            setTimeout(() => { isPurplePeeking.value = false; updateCharacters(); schedulePeek() }, 800)
          }
        }, Math.random() * 3000 + 2000)
      }
    }

    function triggerLoginError() {
      if (errorRecoverTimer) { clearTimeout(errorRecoverTimer); errorRecoverTimer = null }
      const shakeEls = [el(purpleEyes), el(blackEyes), el(orangeEyes), el(yellowEyes), el(yellowMouth), el(orangeMouth)]
      shakeEls.forEach((e) => e && e.classList.remove('shake-head'))
      void document.body.offsetHeight
      isLoginError.value = true; isPasswordFocused.value = false; updateCharacters()
      const om = el(orangeMouth); if (om) om.classList.add('visible')
      setTimeout(() => { shakeEls.forEach((e) => e && e.classList.add('shake-head')) }, 350)
      errorRecoverTimer = setTimeout(() => {
        isLoginError.value = false; errorRecoverTimer = null
        const om2 = el(orangeMouth); if (om2) om2.classList.remove('visible')
        shakeEls.forEach((e) => e && e.classList.remove('shake-head'))
        updateCharacters()
      }, 2500)
    }

    async function handleLogin() {
      const errEl = el(errorMsg)
      const uLabel = el(usernameLabel), pLabel = el(passwordLabel)
      const uInput = el(usernameInput), pInput = el(passwordInput)
      if (errEl) errEl.style.display = 'none'
      if (uInput) uInput.classList.remove('error')
      if (pInput) pInput.classList.remove('error')
      if (uLabel) uLabel.classList.remove('error-label')
      if (pLabel) pLabel.classList.remove('error-label')

      const username = loginForm.username.trim()
      const password = loginForm.password
      if (!username) {
        if (uInput) uInput.classList.add('error')
        if (uLabel) uLabel.classList.add('error-label')
        if (errEl) { errEl.textContent = '请输入用户名'; errEl.style.display = 'block' }
        triggerLoginError(); return
      }
      if (!password || password.length < 6) {
        if (pInput) pInput.classList.add('error')
        if (pLabel) pLabel.classList.add('error-label')
        if (errEl) { errEl.textContent = '密码至少需要6个字符'; errEl.style.display = 'block' }
        triggerLoginError(); return
      }

      loading.value = true
      setTimeout(() => {
        localStorage.setItem('token', 'logged_in_' + Date.now())
        localStorage.setItem('username', username)
        ElMessage.success('登录成功')
        router.push('/')
        loading.value = false
      }, 800)
    }

    function googleLogin() { ElMessage.info('Google登录暂未开放') }

    onMounted(() => {
      document.addEventListener('mousemove', onMouseMove)
      scheduleBlinkPurple(); scheduleBlinkBlack()
      nextTick(() => updateCharacters())
    })

    onUnmounted(() => {
      document.removeEventListener('mousemove', onMouseMove)
      clearTimeout(typingTimer); clearTimeout(errorRecoverTimer)
      clearTimeout(blinkPurpleTimer); clearTimeout(blinkBlackTimer)
      clearTimeout(peekTimer)
    })

    return {
      loginForm, loading, showPassword,
      charPurple, charBlack, charOrange, charYellow,
      purpleEyes, purpleEyeL, purpleEyeR, purplePupilL, purplePupilR,
      blackEyes, blackEyeL, blackEyeR, blackPupilL, blackPupilR,
      orangeEyes, orangePupilL, orangePupilR, orangeMouth,
      yellowEyes, yellowPupilL, yellowPupilR, yellowMouth,
      usernameInput, passwordInput, usernameLabel, passwordLabel,
      errorMsg, btnLogin,
      togglePassword, updateCharacters,
      onUsernameFocus, onUsernameBlur, onPasswordFocus, onPasswordBlur,
      handleLogin, googleLogin
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#login-page {
  display: grid;
  grid-template-columns: 1fr 1fr;
  height: 100vh;
}

.left-panel {
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  background: linear-gradient(135deg, #d4d0dc 0%, #c8c4d0 50%, #bbb7c5 100%);
  padding: 40px 48px;
  overflow: hidden;
}

.left-panel .logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 16px;
  font-weight: 600;
  color: #fff;
  z-index: 10;
  position: relative;
}

.left-panel .logo svg {
  width: 28px;
  height: 28px;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(8px);
  padding: 4px;
  border-radius: 6px;
}

.characters-wrapper {
  position: relative;
  z-index: 10;
  display: flex;
  align-items: flex-end;
  justify-content: center;
  height: 420px;
}

.left-panel .footer-links {
  display: flex;
  gap: 28px;
  font-size: 13px;
  color: rgba(80, 70, 90, 0.7);
  z-index: 10;
  position: relative;
}

.left-panel .footer-links a {
  color: inherit;
  text-decoration: none;
  transition: color 0.2s;
}

.left-panel .footer-links a:hover { color: #333; }

.left-panel::after {
  content: '';
  position: absolute;
  top: 20%;
  right: 15%;
  width: 260px;
  height: 260px;
  background: rgba(180, 170, 200, 0.25);
  border-radius: 50%;
  filter: blur(80px);
}

.left-panel::before {
  content: '';
  position: absolute;
  bottom: 15%;
  left: 10%;
  width: 350px;
  height: 350px;
  background: rgba(200, 195, 210, 0.2);
  border-radius: 50%;
  filter: blur(100px);
}

.right-panel {
  display: flex;
  align-items: center;
  justify-content: center;
  background: #fff;
  padding: 40px;
}

.form-container {
  width: 100%;
  max-width: 400px;
}

.sparkle-icon {
  display: flex;
  justify-content: center;
  margin-bottom: 24px;
}

.sparkle-icon svg {
  width: 32px;
  height: 32px;
}

.form-header {
  text-align: center;
  margin-bottom: 36px;
}

.form-header h1 {
  font-size: 28px;
  font-weight: 700;
  color: #1a1a2e;
  letter-spacing: -0.5px;
  margin-bottom: 6px;
}

.form-header p {
  font-size: 14px;
  color: #888;
}

.form-group { margin-bottom: 20px; }

.form-group label {
  display: block;
  font-size: 13px;
  font-weight: 500;
  color: #333;
  margin-bottom: 8px;
}

.form-group .input-wrapper { position: relative; }

.form-group input {
  width: 100%;
  height: 48px;
  border: none;
  border-bottom: 1.5px solid #e0e0e0;
  padding: 0 40px 0 0;
  font-size: 15px;
  font-family: inherit;
  color: #1a1a2e;
  background: transparent;
  outline: none;
  transition: border-color 0.3s;
}

.form-group input:focus { border-bottom-color: #5b21b6; }
.form-group input::placeholder { color: #ccc; }

.form-group input[type='password']:not(:placeholder-shown) {
  font-family: inherit;
  letter-spacing: 2px;
}

.form-group input[type='password']::-ms-reveal,
.form-group input[type='password']::-ms-clear { display: none; }

.toggle-password {
  position: absolute;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  cursor: pointer;
  color: #666;
  padding: 6px;
  transition: color 0.2s;
}

.toggle-password:hover { color: #333; }

.form-options {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 24px;
}

.remember-me {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  color: #666;
  cursor: pointer;
}

.remember-me input[type='checkbox'] {
  width: 16px;
  height: 16px;
  accent-color: #5b21b6;
  cursor: pointer;
}

.forgot-link {
  font-size: 13px;
  font-weight: 500;
  color: #1a1a2e;
  text-decoration: none;
}

.forgot-link:hover { text-decoration: underline; }

.btn-login {
  width: 100%;
  height: 48px;
  background: #1a1a2e;
  color: #fff;
  border: none;
  border-radius: 25px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s;
  font-family: inherit;
  position: relative;
  overflow: hidden;
}

.btn-login:hover { background: #2d2d44; }
.btn-login:disabled { opacity: 0.7; cursor: not-allowed; }
.btn-login .btn-text { position: relative; z-index: 1; }

.btn-google {
  width: 100%;
  height: 48px;
  background: #fff;
  color: #333;
  border: 1.5px solid #e0e0e0;
  border-radius: 25px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  margin-top: 16px;
  font-family: inherit;
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  transition: border-color 0.3s;
}

.btn-google:hover { border-color: #bbb; }
.btn-google .btn-text { transition: all 0.3s; }

.btn-google .btn-hover-content {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  align-items: center;
  gap: 8px;
  background: #5b21b6;
  color: #fff;
  opacity: 0;
  transition: all 0.3s;
  border-radius: 25px;
  width: 100%;
  height: 100%;
  justify-content: center;
}

.btn-google:hover .btn-text { transform: translateX(40px); opacity: 0; }
.btn-google:hover .btn-hover-content { opacity: 1; }
.google-icon { width: 18px; height: 18px; }

.signup-link {
  text-align: center;
  font-size: 13px;
  color: #888;
  margin-top: 32px;
}

.signup-link a {
  color: #1a1a2e;
  font-weight: 600;
  text-decoration: none;
}

.signup-link a:hover { text-decoration: underline; }

.characters-scene {
  position: relative;
  width: 480px;
  height: 360px;
}

.character {
  position: absolute;
  bottom: 0;
  transition: all 0.7s ease-in-out;
  transform-origin: bottom center;
}

.char-purple {
  left: 60px; width: 170px; height: 370px;
  background: #6c3ff5; border-radius: 10px 10px 0 0; z-index: 1;
}

.char-black {
  left: 220px; width: 115px; height: 290px;
  background: #2d2d2d; border-radius: 8px 8px 0 0; z-index: 2;
}

.char-orange {
  left: 0; width: 230px; height: 190px;
  background: #ff9b6b; border-radius: 115px 115px 0 0; z-index: 3;
}

.char-yellow {
  left: 290px; width: 135px; height: 215px;
  background: #e8d754; border-radius: 68px 68px 0 0; z-index: 4;
}

.eyes {
  position: absolute;
  display: flex;
  transition: all 0.7s ease-in-out;
}

.eyeball {
  border-radius: 50%;
  background: white;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: height 0.15s ease;
  overflow: hidden;
}

.pupil {
  border-radius: 50%;
  background: #2d2d2d;
  transition: transform 0.1s ease-out;
}

.bare-pupil {
  width: 12px; height: 12px;
  border-radius: 50%;
  background: #2d2d2d;
  transition: transform 0.7s ease-in-out;
}

.yellow-mouth {
  position: absolute;
  width: 50px; height: 4px;
  background: #2d2d2d;
  border-radius: 2px;
  transition: all 0.7s ease-in-out;
}

@keyframes shakeHead {
  0%, 100% { translate: 0 0; }
  10% { translate: -9px 0; }
  20% { translate: 7px 0; }
  30% { translate: -6px 0; }
  40% { translate: 5px 0; }
  50% { translate: -4px 0; }
  60% { translate: 3px 0; }
  70% { translate: -2px 0; }
  80% { translate: 1px 0; }
  90% { translate: -0.5px 0; }
}

.eyes.shake-head,
.yellow-mouth.shake-head,
.orange-mouth.shake-head {
  animation: shakeHead 0.8s cubic-bezier(0.36, 0.07, 0.19, 0.97) both;
}

.orange-mouth {
  position: absolute;
  width: 28px; height: 14px;
  border: 3px solid #2d2d2d;
  border-top: none;
  border-radius: 0 0 14px 14px;
  opacity: 0;
  transition: all 0.7s ease-in-out;
}

.orange-mouth.visible { opacity: 1; }

.error-msg {
  display: none;
  padding: 10px 14px;
  font-size: 13px;
  color: #dc2626;
  background: rgba(220, 38, 38, 0.08);
  border: 1px solid rgba(220, 38, 38, 0.2);
  border-radius: 10px;
  margin-bottom: 16px;
}

.form-group input.error { border-bottom-color: #dc2626; }
.form-group label.error-label { color: #dc2626; }

@media (max-width: 900px) {
  #login-page { grid-template-columns: 1fr; }
  .left-panel { display: none; }
}
</style>
