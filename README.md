# belajar-bahasa-inggris-2
// Nama file disarankan: Kata Inggris Widget
// Parameter widget (opsional): Sehari-hari | Kerja | Perjalanan | Idiom | acak

const WORDS = [
  // Sehari-hari
  { word: "Resilient", ipa: "/rɪˈzɪliənt/", cat: "Sehari-hari", meaning: "Tangguh, cepat bangkit", example: "She is resilient after facing setbacks.", exId: "Dia tangguh setelah menghadapi rintangan." },
  { word: "Overwhelmed", ipa: "/ˌoʊvərˈwɛlmd/", cat: "Sehari-hari", meaning: "Kewalahan", example: "I felt overwhelmed by all the messages.", exId: "Saya merasa kewalahan oleh semua pesan itu." },
  { word: "Relatable", ipa: "/rɪˈleɪtəbəl/", cat: "Sehari-hari", meaning: "Mudah dirasakan / relevan", example: "His story is very relatable.", exId: "Ceritanya sangat mudah dirasakan dekat." },
  { word: "Mindful", ipa: "/ˈmaɪndfʊl/", cat: "Sehari-hari", meaning: "Penuh kesadaran, berhati-hati", example: "Be mindful of how you spend your time.", exId: "Perhatikan dengan sadar cara kamu menghabiskan waktu." },
  { word: "Effortless", ipa: "/ˈɛfərtləs/", cat: "Sehari-hari", meaning: "Tampak mudah tanpa usaha berat", example: "She made the presentation look effortless.", exId: "Dia membuat presentasi itu terlihat mudah." },
  { word: "Catch up", ipa: "/kætʃ ʌp/", cat: "Sehari-hari", meaning: "Mengejar ketertinggalan / ngobrol lagi", example: "Let's catch up over coffee this weekend.", exId: "Ayo ngobrol santai sambil ngopi akhir pekan ini." },

  // Kerja
  { word: "Follow up", ipa: "/ˈfɒloʊ ʌp/", cat: "Kerja", meaning: "Menindaklanjuti", example: "I will follow up on your email tomorrow.", exId: "Saya akan menindaklanjuti email kamu besok." },
  { word: "Bottleneck", ipa: "/ˈbɒtəlnɛk/", cat: "Kerja", meaning: "Hambatan / titik macet proses", example: "Approval is the main bottleneck in this project.", exId: "Persetujuan adalah hambatan utama di proyek ini." },
  { word: "Delegate", ipa: "/ˈdɛlɪɡeɪt/", cat: "Kerja", meaning: "Mendelegasikan tugas", example: "Good leaders know how to delegate tasks.", exId: "Pemimpin yang baik tahu cara mendelegasikan tugas." },
  { word: "Align", ipa: "/əˈlaɪn/", cat: "Kerja", meaning: "Menyelaraskan arah / tujuan", example: "Let's align on the goals before we start.", exId: "Mari kita samakan tujuan sebelum mulai." },
  { word: "Feasible", ipa: "/ˈfiːzəbəl/", cat: "Kerja", meaning: "Layak / memungkinkan dilakukan", example: "Is that deadline feasible for the team?", exId: "Apakah tenggat waktu itu memungkinkan bagi tim?" },
  { word: "Deadline", ipa: "/ˈdɛdlaɪn/", cat: "Kerja", meaning: "Tenggat waktu", example: "We need to finish the report before the deadline.", exId: "Kita harus menyelesaikan laporan sebelum tenggat." },

  // Perjalanan
  { word: "Itinerary", ipa: "/aɪˈtɪnərəri/", cat: "Perjalanan", meaning: "Rencana perjalanan", example: "I saved our itinerary on my phone.", exId: "Saya menyimpan rencana perjalanan kita di ponsel." },
  { word: "Layover", ipa: "/ˈleɪoʊvər/", cat: "Perjalanan", meaning: "Transit sementara antar penerbangan", example: "We have a three-hour layover in Singapore.", exId: "Kami transit selama tiga jam di Singapura." },
  { word: "Scenic", ipa: "/ˈsiːnɪk/", cat: "Perjalanan", meaning: "Berpemandangan indah", example: "We took the scenic route along the coast.", exId: "Kami mengambil rute berpemandangan indah di pesisir." },
  { word: "Souvenir", ipa: "/ˌsuːvəˈnɪər/", cat: "Perjalanan", meaning: "Oleh-oleh / cendera mata", example: "I bought a small souvenir for my sister.", exId: "Saya membeli oleh-oleh kecil untuk adik saya." },
  { word: "Wander", ipa: "/ˈwɒndər/", cat: "Perjalanan", meaning: "Berkeliling santai tanpa tujuan pasti", example: "We love to wander around the old town.", exId: "Kami suka berkeliling santai di kota tua." },
  { word: "Boarding", ipa: "/ˈbɔːrdɪŋ/", cat: "Perjalanan", meaning: "Proses naik pesawat / kapal", example: "Boarding starts at gate twelve.", exId: "Proses naik pesawat dimulai di gerbang dua belas." },

  // Idiom
  { word: "Break a leg", ipa: "/breɪk ə lɛɡ/", cat: "Idiom", meaning: "Semoga sukses!", example: "Break a leg at your interview today!", exId: "Semoga sukses di wawancaramu hari ini!" },
  { word: "Piece of cake", ipa: "/piːs əv keɪk/", cat: "Idiom", meaning: "Sangat mudah", example: "That English test was a piece of cake.", exId: "Ujian bahasa Inggris itu sangat mudah." },
  { word: "Call it a day", ipa: "/kɔːl ɪt ə deɪ/", cat: "Idiom", meaning: "Sudahi pekerjaan hari ini", example: "We've done enough—let's call it a day.", exId: "Sudah cukup hari ini, ayo kita sudahi." },
  { word: "Once in a blue moon", ipa: "/wʌns ɪn ə bluː muːn/", cat: "Idiom", meaning: "Sangat jarang terjadi", example: "He eats fast food once in a blue moon.", exId: "Dia sangat jarang makan makanan cepat saji." },
  { word: "Cut corners", ipa: "/kʌt ˈkɔːrnərz/", cat: "Idiom", meaning: "Mengambil jalan pintas asal jadi", example: "Don't cut corners on safety checks.", exId: "Jangan asal-asalan dalam pemeriksaan keselamatan." },
  { word: "Under the weather", ipa: "/ˈʌndər ðə ˈwɛðər/", cat: "Idiom", meaning: "Kurang enak badan", example: "I'm feeling a bit under the weather today.", exId: "Saya merasa agak kurang enak badan hari ini." }
];

// ===== FILTER & PEMILIHAN KATA =====
function getFilteredPool(rawParam) {
  const param = (rawParam || "").trim().toLowerCase();
  if (!param || param === "acak" || param === "semua") return WORDS;
  const matched = WORDS.filter(w => w.cat.toLowerCase() === param);
  return matched.length > 0 ? matched : WORDS;
}

function pickWordIndex(pool, rawParam) {
  const param = (rawParam || "").trim().toLowerCase();
  if (param === "acak") {
    return Math.floor(Math.random() * pool.length);
  }
  // Berganti otomatis tiap 1 jam
  const hourStamp = Math.floor(Date.now() / (60 * 60 * 1000));
  return hourStamp % pool.length;
}

// ===== WARNA TEMA =====
const THEME = {
  gradStart: new Color("#0F172A"),
  gradMid: new Color("#1E293B"),
  gradEnd: new Color("#1E1B4B"),
  textPrimary: new Color("#F8FAFC"),
  textSecondary: new Color("#94A3B8"),
  textMuted: new Color("#CBD5E1"),
  accent: new Color("#38BDF8"),
  pillBg: new Color("#38BDF8", 0.18),
  catBg: new Color("#818CF8", 0.22),
  catText: new Color("#C7D2FE"),
  boxBg: new Color("#FFFFFF", 0.06)
};

function createSpeakerIcon(container, size, color) {
  const sym = SFSymbol.named("speaker.wave.2.fill");
  if (!sym) return;
  const img = container.addImage(sym.image);
  img.imageSize = new Size(size, size);
  img.tintColor = color;
}

function buildWidget(family, rawParam) {
  const pool = getFilteredPool(rawParam);
  const pos = pickWordIndex(pool, rawParam);
  const item = pool[pos];
  const globalIdx = WORDS.indexOf(item);

  const widget = new ListWidget();

  // Gradasi latar belakang
  const grad = new LinearGradient();
  grad.colors = [THEME.gradStart, THEME.gradMid, THEME.gradEnd];
  grad.locations = [0, 0.55, 1];
  grad.startPoint = new Point(0, 0);
  grad.endPoint = new Point(1, 1);
  widget.backgroundGradient = grad;

  // Refresh otomatis sekitar 1 jam sekali
  widget.refreshAfterDate = new Date(Date.now() + 60 * 60 * 1000);

  // Tautan saat widget diketuk -> langsung ucapkan kata
  try {
    const baseUrl = URLScheme.forRunningScript();
    const sep = baseUrl.includes("?") ? "&" : "?";
    const catParam = rawParam ? `&cat=${encodeURIComponent(rawParam)}` : "";
    widget.url = `${baseUrl}${sep}action=speak&idx=${globalIdx}${catParam}`;
  } catch (e) {
    // Abaikan jika skrip belum disimpan
  }

  const isSmall = family === "small";
  const isLarge = family === "large";

  if (isSmall) {
    widget.setPadding(12, 12, 12, 12);

    // Baris atas: kategori + ikon speaker
    const top = widget.addStack();
    top.layoutHorizontally();
    top.centerAlignContent();

    const badge = top.addStack();
    badge.backgroundColor = THEME.catBg;
    badge.cornerRadius = 6;
    badge.setPadding(2, 6, 2, 6);
    const catTxt = badge.addText(item.cat.toUpperCase());
    catTxt.font = Font.semiboldSystemFont(8);
    catTxt.textColor = THEME.catText;

    top.addSpacer();
    createSpeakerIcon(top, 13, THEME.accent);

    widget.addSpacer();

    // Kata & IPA
    const wordTxt = widget.addText(item.word);
    wordTxt.font = Font.boldSystemFont(18);
    wordTxt.textColor = THEME.textPrimary;
    wordTxt.minimumScaleFactor = 0.6;
    wordTxt.lineLimit = 2;

    widget.addSpacer(2);

    const ipaTxt = widget.addText(item.ipa);
    ipaTxt.font = Font.systemFont(10);
    ipaTxt.textColor = THEME.accent;
    ipaTxt.lineLimit = 1;
    ipaTxt.minimumScaleFactor = 0.7;

    widget.addSpacer(5);

    const meaningTxt = widget.addText(item.meaning);
    meaningTxt.font = Font.mediumSystemFont(11);
    meaningTxt.textColor = THEME.textMuted;
    meaningTxt.lineLimit = 2;
    meaningTxt.minimumScaleFactor = 0.8;

    widget.addSpacer();

    // Petunjuk tap
    const hint = widget.addText("Ketuk untuk dengar");
    hint.font = Font.mediumSystemFont(9);
    hint.textColor = THEME.textSecondary;

  } else {
    // Ukuran Sedang (medium) & Besar (large)
    widget.setPadding(14, 16, 14, 16);

    // Header: Badge kategori + Tombol visual Pronounce
    const top = widget.addStack();
    top.layoutHorizontally();
    top.centerAlignContent();

    const badge = top.addStack();
    badge.backgroundColor = THEME.catBg;
    badge.cornerRadius = 7;
    badge.setPadding(3, 8, 3, 8);
    const catTxt = badge.addText(item.cat.toUpperCase());
    catTxt.font = Font.semiboldSystemFont(9);
    catTxt.textColor = THEME.catText;

    top.addSpacer();

    const speakPill = top.addStack();
    speakPill.layoutHorizontally();
    speakPill.centerAlignContent();
    speakPill.backgroundColor = THEME.pillBg;
    speakPill.cornerRadius = 10;
    speakPill.setPadding(4, 9, 4, 9);
    speakPill.spacing = 4;
    createSpeakerIcon(speakPill, 11, THEME.accent);
    const speakLabel = speakPill.addText("Ucapkan");
    speakLabel.font = Font.semiboldSystemFont(10);
    speakLabel.textColor = THEME.accent;

    widget.addSpacer(isLarge ? 12 : 8);

    // Kata utama
    const wordRow = widget.addStack();
    wordRow.layoutHorizontally();
    wordRow.bottomAlignContent();
    wordRow.spacing = 8;

    const wordTxt = wordRow.addText(item.word);
    wordTxt.font = Font.boldSystemFont(isLarge ? 26 : 22);
    wordTxt.textColor = THEME.textPrimary;
    wordTxt.minimumScaleFactor = 0.65;
    wordTxt.lineLimit = 1;

    if (!isLarge) {
      const ipaTxt = wordRow.addText(item.ipa);
      ipaTxt.font = Font.systemFont(11);
      ipaTxt.textColor = THEME.accent;
      ipaTxt.lineLimit = 1;
      ipaTxt.minimumScaleFactor = 0.7;
    }

    if (isLarge) {
      widget.addSpacer(3);
      const ipaLarge = widget.addText(item.ipa);
      ipaLarge.font = Font.systemFont(13);
      ipaLarge.textColor = THEME.accent;
    }

    widget.addSpacer(isLarge ? 6 : 3);

    // Arti Bahasa Indonesia
    const meaningTxt = widget.addText(item.meaning);
    meaningTxt.font = Font.mediumSystemFont(isLarge ? 15 : 13);
    meaningTxt.textColor = THEME.textMuted;
    meaningTxt.lineLimit = 2;

    widget.addSpacer(isLarge ? 12 : 8);

    // Kotak contoh kalimat
    const exBox = widget.addStack();
    exBox.layoutVertically();
    exBox.backgroundColor = THEME.boxBg;
    exBox.cornerRadius = 10;
    exBox.setPadding(isLarge ? 10 : 6, 10, isLarge ? 10 : 6, 10);

    const exEn = exBox.addText(`"${item.example}"`);
    exEn.font = Font.italicSystemFont(isLarge ? 13 : 11);
    exEn.textColor = THEME.textPrimary;
    exEn.lineLimit = 2;

    if (isLarge) {
      exBox.addSpacer(4);
      const exId = exBox.addText(item.exId);
      exId.font = Font.systemFont(11);
      exId.textColor = THEME.textSecondary;
      exId.lineLimit = 2;
    }

    // Tambahan daftar kata berikutnya khusus ukuran Besar
    if (isLarge && pool.length > 1) {
      widget.addSpacer(14);
      const nextHeader = widget.addText("KATA BERIKUTNYA");
      nextHeader.font = Font.semiboldSystemFont(10);
      nextHeader.textColor = THEME.textSecondary;
      widget.addSpacer(6);

      const count = Math.min(3, pool.length - 1);
      for (let i = 1; i <= count; i++) {
        const nextItem = pool[(pos + i) % pool.length];
        const row = widget.addStack();
        row.layoutHorizontally();
        row.centerAlignContent();
        row.setPadding(4, 0, 4, 0);

        const w = row.addText(nextItem.word);
        w.font = Font.semiboldSystemFont(12);
        w.textColor = THEME.textPrimary;
        w.lineLimit = 1;

        row.addSpacer();

        const m = row.addText(nextItem.meaning);
        m.font = Font.systemFont(11);
        m.textColor = THEME.textSecondary;
        m.lineLimit = 1;
      }
    }

    widget.addSpacer();
  }

  return widget;
}

// ===== POPUP & PRONOUNCE SAAT WIDGET DIKETUK =====
async function runPronounceDialog(startGlobalIdx, catParam) {
  const pool = getFilteredPool(catParam);
  const startItem = WORDS[startGlobalIdx] || pool[0];
  let poolPos = Math.max(0, pool.findIndex(w => w.word === startItem.word));
  let speakMode = "word"; // otomatis ucapkan kata saat pertama terbuka

  while (true) {
    const item = pool[poolPos];

    if (speakMode === "word") {
      Speech.speak(item.word);
    } else if (speakMode === "example") {
      Speech.speak(item.example);
    }

    const alert = new Alert();
    alert.title = `${item.word}  ${item.ipa}`;
    alert.message = `[${item.cat}]\nArti: ${item.meaning}\n\nContoh:\n"${item.example}"\n(${item.exId})`;
    alert.addAction("🔊 Ucapkan Kata");
    alert.addAction("🗣 Ucapkan Contoh");
    alert.addAction("➡️ Kata Berikutnya");
    alert.addCancelAction("Tutup");

    const choice = await alert.present();
    if (choice === 0) {
      speakMode = "word";
    } else if (choice === 1) {
      speakMode = "example";
    } else if (choice === 2) {
      poolPos = (poolPos + 1) % pool.length;
      speakMode = "word";
    } else {
      break;
    }
  }
}

// ===== EKSEKUSI UTAMA =====
async function main() {
  if (config.runsInWidget) {
    const family = config.widgetFamily || "medium";
    const widget = buildWidget(family, args.widgetParameter);
    Script.setWidget(widget);
    Script.complete();
    return;
  }

  // Saat widget diketuk dari Layar Utama
  const q = args.queryParameters || {};
  if (q.action === "speak") {
    const idx = parseInt(q.idx, 10);
    const safeIdx = !isNaN(idx) && idx >= 0 && idx < WORDS.length ? idx : 0;
    await runPronounceDialog(safeIdx, q.cat || "");
    Script.complete();
    return;
  }

  // Saat dijalankan langsung di dalam aplikasi Scriptable (pratinjau)
  const preview = buildWidget("medium", "");
  await preview.presentMedium();
  Script.complete();
}

await main();
