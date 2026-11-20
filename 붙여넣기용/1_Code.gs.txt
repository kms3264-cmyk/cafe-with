/* =====================================================================
   배리어 프리 QR 탐험 - 구글 Apps Script (서버 + 화면 게시)
   - 이 파일은 Apps Script의 Code.gs 에 붙여 넣습니다.
   - index.html(학생용), admin.html(관리자 모드)도 같은 프로젝트에 HTML 파일로 추가합니다.
   - 비밀번호는 스프레드시트의 '설정' 탭에서 바꿀 수 있습니다.
   - 문제와 쿠폰은 관리자 모드에서 고칩니다. 아래 DEFAULT_CONTENT 는 처음 한 번만 쓰입니다.
   ===================================================================== */

var DEFAULT_CONTENT = {
  eventTitle: "배리어 프리 QR 탐험",
  cafeName: "카페 WITH(통합교육지원1,2실)",
  couponLimit: 40, // 선착순 쿠폰 수 (0이면 제한 없음)
  coupons: [
    { id: "gold", min: 9, name: "음료 쿠폰", icon: "☕", benefit: "음료 1잔" }
  ],
  stations: [
    { code: "R7KD", place: "중앙현관", icon: "🚪", question: "‘배리어 프리’는 무슨 뜻일까요?",
      choices: ["장애물이 없는 환경을 만드는 것", "건물 입장료를 받지 않는 것", "장애인만 쓰는 공간을 따로 만드는 것"], answer: 1,
      explain: "배리어(barrier)는 ‘장벽’, 프리(free)는 ‘없음’이라는 뜻이에요. 건물의 턱뿐 아니라 정보와 마음의 장벽을 없애는 것도 배리어 프리예요." },
    { code: "M3PX", place: "경사로", icon: "♿", question: "경사로는 누구에게 도움이 될까요?",
      choices: ["휠체어를 타는 사람만", "다리를 다친 사람만", "휠체어, 유모차, 수레를 쓰는 사람 모두"], answer: 3,
      explain: "경사로는 바퀴를 쓰는 사람과 걷기 힘든 사람 모두에게 편리해요. 이렇게 모두가 쓰기 좋게 만드는 것을 ‘유니버설 디자인’이라고 해요." },
    { code: "T9WH", place: "복도", icon: "🟨", question: "길게 줄무늬가 있는 점자블록은 무엇을 알려 줄까요?",
      choices: ["멈추세요", "이 방향으로 가세요", "여기는 화장실이에요"], answer: 2,
      explain: "줄무늬 블록은 가는 방향을, 동그란 점 블록은 멈춤과 주의를 알려 줘요. 점자블록 위에 물건을 두면 시각장애인의 길이 막혀요." },
    { code: "C4NZ", place: "엘리베이터", icon: "🛗", question: "엘리베이터 안의 거울은 휠체어 이용자에게 어떤 도움을 줄까요?",
      choices: ["옷차림을 확인하게 해 줘요", "엘리베이터가 넓어 보이게 해 줘요", "뒤로 나갈 때 뒤쪽을 볼 수 있게 해 줘요"], answer: 3,
      explain: "엘리베이터 안에서 휠체어를 돌리기 어려울 때는 뒤로 나가야 해요. 거울이 있으면 뒤쪽을 보고 안전하게 나갈 수 있어요." },
    { code: "H6QF", place: "화장실", icon: "🚻", question: "장애인 화장실이 넓은 가장 큰 이유는 무엇일까요?",
      choices: ["휠체어가 들어가서 돌 수 있도록", "물건을 쌓아 둘 수 있도록", "여러 사람이 함께 쓸 수 있도록"], answer: 1,
      explain: "휠체어가 움직일 공간이 있어야 혼자서도 화장실을 쓸 수 있어요. 그래서 장애인 화장실을 창고처럼 쓰면 안 돼요." },
    { code: "L2VB", place: "도서관", icon: "📚", question: "눈이 보이지 않는 사람은 책을 읽을 수 없다.",
      choices: ["맞아요 (O)", "아니에요 (X)"], answer: 2,
      explain: "점자책, 음성으로 듣는 책, 글자를 읽어 주는 프로그램으로 책을 읽을 수 있어요. 읽는 방법이 다를 뿐이에요." },
    { code: "J8DS", place: "강당", icon: "🤟", question: "한국수어는 한국어와 같은 자격을 가진 우리나라의 공용어이다.",
      choices: ["맞아요 (O)", "아니에요 (X)"], answer: 1,
      explain: "한국수화언어법에 따라 한국수어는 한국어와 동등한 자격을 가진 농인의 공용어예요. 수어는 몸짓이 아니라 하나의 언어예요." },
    { code: "P5GY", place: "매점", icon: "🖥️", question: "키오스크를 모두가 쓰기 좋게 만드는 방법이 아닌 것은 무엇일까요?",
      choices: ["음성으로 안내해 주기", "글자를 아주 작게 만들기", "휠체어에서도 닿는 높이로 만들기"], answer: 2,
      explain: "큰 글자, 음성 안내, 낮은 화면이 있으면 더 많은 사람이 혼자서 주문할 수 있어요." },
    { code: "A7UE", place: "카페 입구", icon: "🦮", question: "안내견은 시각장애인과 함께 카페에 들어갈 수 있다.",
      choices: ["맞아요 (O)", "아니에요 (X)"], answer: 1,
      explain: "장애인복지법에 따라 정당한 이유 없이 장애인 보조견의 출입을 거부할 수 없어요. 일하는 안내견은 만지거나 부르지 말고 조용히 지켜봐 주세요." }
  ]
};

var SHEETS = {
  settings: { name: "설정", headers: ["항목", "값", "설명"] },
  log: { name: "기록", headers: ["시간", "참여자", "문제 코드", "고른 답", "정답"] },
  coupons: { name: "쿠폰", headers: ["쿠폰 번호", "참여자", "쿠폰", "혜택", "맞힌 수", "발급 시간", "사용 시간", "쿠폰 ID"] }
};

/** 처음 한 번 실행: 탭, 기본 비밀번호, 기본 문제를 만들고 권한을 허용받습니다. */
function setup() {
  sheet_("settings"); sheet_("log"); sheet_("coupons");
  if (!getSetting_("adminPin")) setSetting_("adminPin", "1234", "관리자 비밀번호 (꼭 바꿔 주세요)");
  if (!getSetting_("staffPin")) setSetting_("staffPin", "2580", "바리스타 비밀번호");
  if (!getSetting_("content")) setSetting_("content", JSON.stringify(DEFAULT_CONTENT), "문제와 쿠폰 설정 (관리자 모드에서 고쳐 주세요)");
}

/* ---------- 화면 게시 ---------- */
// 학생용: 웹 앱 주소 (QR은 주소 뒤에 ?s=문제코드)
// 관리자용: 웹 앱 주소 뒤에 ?page=admin
function doGet(e) {
  var p = (e && e.parameter) || {}, isAdmin = p.page === "admin";
  if (!getSetting_("content")) setup();
  var content = content_();
  var t = HtmlService.createTemplateFromFile(isAdmin ? "admin" : "index");
  var data = isAdmin ? { appUrl: ScriptApp.getService().getUrl() }
                     : { content: content, start: String(p.s || "").trim().toUpperCase(), remaining: remaining_(content) };
  t.data = JSON.stringify(data).replace(/</g, "\\u003c").replace(/\u2028/g, "\\u2028").replace(/\u2029/g, "\\u2029");
  return t.evaluate()
    .setTitle(isAdmin ? "관리자 모드" : (content && content.eventTitle) || "배리어 프리 QR 탐험")
    .addMetaTag("viewport", "width=device-width, initial-scale=1");
}

/* ---------- 화면에서 부르는 함수 (google.script.run.api) ---------- */
function api(b) {
  b = b || {};
  try {
    if (b.action === "answer") return answer_(b);
    if (b.action === "issue") return issue_(b);
    if (b.action === "redeem") return redeem_(b.no, b.pin);
    if (b.action === "coupon") return { ok: true, coupon: findCoupon_("player", b.player) };
    if (b.action === "remaining") { var r = remaining_(content_()); r.ok = true; return r; }
    if (b.action === "admin") return admin_(b);
    return { ok: false, error: "unknown_action" };
  } catch (err) {
    return { ok: false, error: "server_error", message: String(err) };
  }
}

/* ---------- 학생 ---------- */
function answer_(b) {
  var content = content_();
  if (!content) return { ok: false, error: "no_content" };
  var station = content.stations.filter(function (s) { return s.code === b.code; })[0];
  if (!station || !b.player) return { ok: false, error: "unknown_code" };
  var prev = firstAnswers_()[b.player];
  if (prev && prev[b.code]) return { ok: true, correct: prev[b.code].correct, duplicate: true };
  var choice = Number(b.choice), correct = choice === Number(station.answer);
  sheet_("log").appendRow([new Date(), String(b.player), b.code, choice, correct ? "O" : "X"]);
  return { ok: true, correct: correct };
}

function issue_(b) {
  if (!b.player) return { ok: false, error: "no_player" };
  var lock = LockService.getScriptLock();
  lock.waitLock(15000);
  try {
    var existing = findCoupon_("player", b.player);
    if (existing) return { ok: true, coupon: existing };
    var content = content_();
    if (!content) return { ok: false, error: "no_content" };
    var codes = {};
    content.stations.forEach(function (s) { codes[s.code] = true; });
    var mine = firstAnswers_()[b.player] || {}, n = 0;
    Object.keys(mine).forEach(function (k) { if (codes[k] && mine[k].correct) n++; });
    var tier = content.coupons.slice().sort(function (x, y) { return y.min - x.min; })
      .filter(function (t) { return n >= Number(t.min); })[0];
    if (!tier) return { ok: false, error: "not_enough", correct: n };
    var left = remaining_(content);
    if (left.limit && left.remaining <= 0) return { ok: false, error: "sold_out", remaining: left };
    var no = newCouponNo_();
    sheet_("coupons").appendRow([no, String(b.player), tier.name, tier.benefit, n, new Date(), "", tier.id]);
    return { ok: true, coupon: findCoupon_("no", no), remaining: remaining_(content) };
  } finally {
    lock.releaseLock();
  }
}

function redeem_(no, pin) {
  var s = settings_();
  pin = String(pin || "");
  if (!pin || (pin !== s.staffPin && pin !== s.adminPin)) return { ok: false, error: "wrong_pin" };
  var lock = LockService.getScriptLock();
  lock.waitLock(15000);
  try {
    var sh = sheet_("coupons"), rows = sh.getDataRange().getValues();
    no = String(no || "").trim().toUpperCase();
    for (var i = 1; i < rows.length; i++) {
      if (String(rows[i][0]) !== no) continue;
      if (rows[i][6]) return { ok: false, error: "used", coupon: couponObj_(rows[i]) };
      sh.getRange(i + 1, 7).setValue(new Date());
      return { ok: true, coupon: findCoupon_("no", no) };
    }
    return { ok: false, error: "no_coupon" };
  } finally {
    lock.releaseLock();
  }
}

/* ---------- 관리자 ---------- */
function admin_(b) {
  var s = settings_();
  if (String(b.pin || "") !== s.adminPin) return { ok: false, error: "wrong_pin" };
  if (b.op === "login") return { ok: true, content: content_(), staffPin: s.staffPin };
  if (b.op === "stats") return stats_();
  if (b.op === "redeem") return redeem_(b.no, s.adminPin);
  if (b.op === "saveContent") {
    var problem = validate_(b.content);
    if (problem) return { ok: false, error: "invalid", message: problem };
    setSetting_("content", JSON.stringify(b.content), "문제와 쿠폰 설정 (관리자 모드에서 고쳐 주세요)");
    return { ok: true };
  }
  if (b.op === "setStaffPin") {
    if (!/^\d{4,8}$/.test(String(b.staffPin || ""))) return { ok: false, error: "invalid", message: "바리스타 비밀번호는 숫자 4~8자리로 정해 주세요." };
    setSetting_("staffPin", String(b.staffPin), "바리스타 비밀번호");
    return { ok: true };
  }
  if (b.op === "reset") {
    var lock = LockService.getScriptLock();
    lock.waitLock(15000);
    try {
      ["log", "coupons"].forEach(function (k) {
        var sh = sheet_(k), last = sh.getLastRow();
        if (last > 1) sh.deleteRows(2, last - 1);
      });
    } finally { lock.releaseLock(); }
    return { ok: true };
  }
  return { ok: false, error: "unknown_op" };
}

function stats_() {
  var first = firstAnswers_(), perCode = {}, answered = 0;
  Object.keys(first).forEach(function (p) {
    Object.keys(first[p]).forEach(function (code) {
      var c = perCode[code] || (perCode[code] = { tries: 0, correct: 0 });
      c.tries++; answered++;
      if (first[p][code].correct) c.correct++;
    });
  });
  var coupons = sheet_("coupons").getDataRange().getValues().slice(1).map(couponObj_)
    .sort(function (a, b) { return b.issuedAt - a.issuedAt; });
  var left = remaining_(content_());
  return {
    ok: true, at: Date.now(), players: Object.keys(first).length, answered: answered, perCode: perCode,
    limit: left.limit, remaining: left.remaining,
    issued: coupons.length, used: coupons.filter(function (c) { return c.usedAt; }).length, coupons: coupons
  };
}

function validate_(c) {
  if (!c || !c.stations || !c.stations.length) return "문제가 하나도 없어요.";
  if (!c.coupons || !c.coupons.length) return "쿠폰 기준이 없어요.";
  var lim = Number(c.couponLimit || 0);
  if (!(lim >= 0) || Math.floor(lim) !== lim) return "선착순 쿠폰 수는 0 이상의 정수로 적어 주세요.";
  var seen = {};
  for (var i = 0; i < c.stations.length; i++) {
    var s = c.stations[i], n = (i + 1) + "번 문제: ";
    if (!/^[A-Z0-9]{4}$/.test(s.code || "")) return n + "코드가 올바르지 않아요.";
    if (seen[s.code]) return n + "코드가 다른 문제와 겹쳐요.";
    seen[s.code] = true;
    if (!s.question) return n + "문제 문장이 비어 있어요.";
    if (!s.choices || s.choices.length < 2) return n + "보기가 2개 이상 필요해요.";
    if (!(s.answer >= 1 && s.answer <= s.choices.length)) return n + "정답 번호가 보기 범위를 벗어나요.";
  }
  for (var j = 0; j < c.coupons.length; j++) {
    if (!c.coupons[j].name || !(Number(c.coupons[j].min) >= 1)) return (j + 1) + "번째 쿠폰의 이름이나 기준이 비어 있어요.";
  }
  return "";
}

/* ---------- 도움 함수 ---------- */
function sheet_(key) {
  var def = SHEETS[key], ss = SpreadsheetApp.getActiveSpreadsheet(), sh = ss.getSheetByName(def.name);
  if (!sh) {
    sh = ss.insertSheet(def.name);
    sh.appendRow(def.headers);
    sh.setFrozenRows(1);
    if (key === "settings") sh.getRange("B:B").setNumberFormat("@");
  }
  return sh;
}

function settings_() {
  var out = {};
  sheet_("settings").getDataRange().getValues().slice(1).forEach(function (r) { if (r[0]) out[String(r[0])] = String(r[1]); });
  return out;
}
function getSetting_(k) { return settings_()[k] || ""; }
function setSetting_(k, v, note) {
  var sh = sheet_("settings"), rows = sh.getDataRange().getValues();
  for (var i = 1; i < rows.length; i++) {
    if (String(rows[i][0]) === k) { sh.getRange(i + 1, 2).setValue(v); return; }
  }
  sh.appendRow([k, v, note || ""]);
}

function content_() {
  var raw = getSetting_("content");
  if (!raw) return null;
  var c = JSON.parse(raw);
  // 예전에 저장한 설정에는 선착순 수가 없어서 기본값을 씁니다.
  if (c.couponLimit === undefined || c.couponLimit === null || c.couponLimit === "") c.couponLimit = DEFAULT_CONTENT.couponLimit;
  return c;
}

/** 선착순 쿠폰이 몇 개 남았는지 셉니다. limit 이 0 이면 제한이 없습니다. */
function remaining_(content) {
  var limit = Number((content && content.couponLimit) || 0);
  var issued = Math.max(0, sheet_("coupons").getLastRow() - 1);
  return { limit: limit, issued: issued, remaining: limit ? Math.max(0, limit - issued) : null };
}

/** 참여자별로 문제마다 처음 낸 답만 모읍니다. */
function firstAnswers_() {
  var out = {};
  sheet_("log").getDataRange().getValues().slice(1).forEach(function (r) {
    var p = String(r[1]), code = String(r[2]);
    if (!p) return;
    var m = out[p] || (out[p] = {});
    if (!m[code]) m[code] = { correct: r[4] === "O" };
  });
  return out;
}

function ms_(v) {
  if (!v) return null;
  var t = v instanceof Date ? v.getTime() : new Date(v).getTime();
  return isNaN(t) ? null : t;
}
function couponObj_(r) {
  return { no: String(r[0]), tierName: String(r[2]), benefit: String(r[3]), correct: Number(r[4]),
    issuedAt: ms_(r[5]), usedAt: ms_(r[6]), tierId: String(r[7] || "") };
}
function findCoupon_(field, value) {
  if (!value) return null;
  var col = field === "no" ? 0 : 1, rows = sheet_("coupons").getDataRange().getValues();
  for (var i = 1; i < rows.length; i++) if (String(rows[i][col]) === String(value)) return couponObj_(rows[i]);
  return null;
}
function newCouponNo_() {
  var used = {};
  sheet_("coupons").getDataRange().getValues().slice(1).forEach(function (r) { used[String(r[0])] = true; });
  for (var i = 0; i < 200; i++) {
    var no = "W" + Math.floor(1000 + Math.random() * 9000);
    if (!used[no]) return no;
  }
  return "W" + Date.now().toString().slice(-6);
}
