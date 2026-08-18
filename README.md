# 24BDA70363-1.1.2--sandesh-sharma-FULL-STACK
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<title>Create Story</title>

<!-- Tailwind (CDN build, works offline-ish via file://) -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- React + ReactDOM -->
<script src="https://unpkg.com/react@18/umd/react.development.js" crossorigin></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>

<!-- Babel so JSX runs directly in the browser, no build step needed -->
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

<!-- react-icons doesn't have a CDN build, so the few icons used are inlined as tiny React components below -->
</head>
<body>

<div id="root"></div>

<script type="text/babel">
const { useState, useRef } = React;

/* ---- inline icon components (stand-ins for react-icons/fa) ---- */
const FaInstagram = (props) => (
  <svg viewBox="0 0 448 512" width="1em" height="1em" fill="currentColor" {...props}>
    <path d="M224.1 141c-63.6 0-114.9 51.3-114.9 114.9s51.3 114.9 114.9 114.9S339 319.5 339 255.9 287.7 141 224.1 141zm0 189.6c-41.1 0-74.7-33.5-74.7-74.7s33.5-74.7 74.7-74.7 74.7 33.5 74.7 74.7-33.6 74.7-74.7 74.7zm146.4-194.3c0 14.9-12 26.8-26.8 26.8-14.9 0-26.8-12-26.8-26.8s12-26.8 26.8-26.8 26.8 12 26.8 26.8zm76.1 27.2c-1.7-35.9-9.9-67.7-36.2-93.9-26.2-26.2-58-34.4-93.9-36.2-37-2.1-147.9-2.1-184.9 0-35.8 1.7-67.6 9.9-93.9 36.1s-34.4 58-36.2 93.9c-2.1 37-2.1 147.9 0 184.9 1.7 35.9 9.9 67.7 36.2 93.9s58 34.4 93.9 36.2c37 2.1 147.9 2.1 184.9 0 35.9-1.7 67.7-9.9 93.9-36.2 26.2-26.2 34.4-58 36.2-93.9 2.1-37 2.1-147.8 0-184.8zM398.8 388c-7.8 19.6-22.9 34.7-42.6 42.6-29.5 11.7-99.5 9-132.1 9s-102.7 2.6-132.1-9c-19.6-7.8-34.7-22.9-42.6-42.6-11.7-29.5-9-99.5-9-132.1s-2.6-102.7 9-132.1c7.8-19.6 22.9-34.7 42.6-42.6 29.5-11.7 99.5-9 132.1-9s102.7-2.6 132.1 9c19.6 7.8 34.7 22.9 42.6 42.6 11.7 29.5 9 99.5 9 132.1s2.7 102.7-9 132.1z"/>
  </svg>
);
const FaFacebook = (props) => (
  <svg viewBox="0 0 512 512" width="1em" height="1em" fill="currentColor" {...props}>
    <path d="M504 256C504 119 393 8 256 8S8 119 8 256c0 123.8 90.7 226.4 209.3 245V327.7h-63V256h63v-54.6c0-62.2 37-96.5 93.7-96.5 27.1 0 55.5 4.8 55.5 4.8v61h-31.3c-30.8 0-40.4 19.1-40.4 38.7V256h68.8l-11 71.7h-57.8V501C413.3 482.4 504 379.8 504 256z"/>
  </svg>
);
const FaWhatsapp = (props) => (
  <svg viewBox="0 0 448 512" width="1em" height="1em" fill="currentColor" {...props}>
    <path d="M380.9 97.1C339 55.1 283.2 32 223.9 32c-122.4 0-222 99.6-222 222 0 39.1 10.2 77.3 29.6 111L0 480l117.7-30.9c32.4 17.7 68.9 27 106.1 27h.1c122.3 0 224.1-99.6 224.1-222 0-59.3-25.2-115-67.1-157zm-157 341.6c-33.2 0-65.7-8.9-94-25.7l-6.7-4-69.8 18.3L72 359.2l-4.4-7c-18.5-29.4-28.2-63.3-28.2-98.2 0-101.7 82.8-184.5 184.6-184.5 49.3 0 95.6 19.2 130.4 54.1 34.8 34.9 56.2 81.2 56.1 130.5 0 101.8-84.9 184.6-186.6 184.6zm101.2-138.2c-5.5-2.8-32.8-16.2-37.9-18-5.1-1.9-8.8-2.8-12.5 2.8-3.7 5.6-14.3 18-17.6 21.8-3.2 3.7-6.5 4.2-12 1.4-32.6-16.3-54-29.1-75.5-66-5.7-9.8 5.7-9.1 16.3-30.3 1.8-3.7.9-6.9-.5-9.7-1.4-2.8-12.5-30.1-17.1-41.2-4.5-10.8-9.1-9.3-12.5-9.5-3.2-.2-6.9-.2-10.6-.2-3.7 0-9.7 1.4-14.8 6.9-5.1 5.6-19.4 19-19.4 46.3 0 27.3 19.9 53.7 22.6 57.4 2.8 3.7 39.1 59.7 94.8 83.8 35.2 15.2 49 16.5 66.6 13.9 10.7-1.6 32.8-13.4 37.4-26.4 4.6-13 4.6-24.1 3.2-26.4-1.3-2.5-5-3.9-10.5-6.6z"/>
  </svg>
);
const FaImage = (props) => (
  <svg viewBox="0 0 512 512" width="1em" height="1em" fill="currentColor" {...props}>
    <path d="M448 80H64a64.06 64.06 0 00-64 64v224a64.06 64.06 0 0064 64h384a64.06 64.06 0 0064-64V144a64.06 64.06 0 00-64-64zM64 128h384a16 16 0 0116 16v144l-59.9-59.9a48 48 0 00-67.9 0L226 338.3l-38.1-38.1a48 48 0 00-67.9 0L48 372.4V144a16 16 0 0116-16zm384 256H64a16 16 0 01-16-16v-25.4l104-104a16 16 0 0122.6 0l82.1 82.1 22.6-22.6-22.6 22.6L338.4 238a16 16 0 0122.6 0L464 341.3V368a16 16 0 01-16 16zM176 272a48 48 0 1048-48 48.05 48.05 0 00-48 48z"/>
  </svg>
);
const FaTimes = (props) => (
  <svg viewBox="0 0 352 512" width="1em" height="1em" fill="currentColor" {...props}>
    <path d="M242.72 256l100.07-100.07a26.7 26.7 0 000-37.75l-26.9-26.9a26.7 26.7 0 00-37.75 0L176.07 191.35 76 91.28a26.7 26.7 0 00-37.75 0l-26.9 26.9a26.7 26.7 0 000 37.75L111.42 256 11.35 356.07a26.7 26.7 0 000 37.75l26.9 26.9a26.7 26.7 0 0037.75 0l100.07-100.07 100.07 100.07a26.7 26.7 0 0037.75 0l26.9-26.9a26.7 26.7 0 000-37.75z"/>
  </svg>
);
const FaPlay = (props) => (
  <svg viewBox="0 0 384 512" width="1em" height="1em" fill="currentColor" {...props}>
    <path d="M73 39.1L361 231.9c9.5 6.3 9.5 20.1 0 26.4L73 471.1c-10.6 7-24.7-.6-24.7-13.2V52.3c0-12.6 14.1-20.2 24.7-13.2z"/>
  </svg>
);
/* ---------------------------------------------------------------- */

const PLATFORMS = [
  {
    id: "instagram",
    name: "Instagram",
    sub: "Share to your Instagram Story",
    icon: FaInstagram,
    iconColor: "text-pink-500",
    activeBg: "bg-pink-50",
    activeBorder: "border-pink-500",
    dotBg: "bg-pink-500 border-pink-500",
  },
  {
    id: "facebook",
    name: "Facebook",
    sub: "Share to Facebook Story",
    icon: FaFacebook,
    iconColor: "text-blue-600",
    activeBg: "bg-blue-50",
    activeBorder: "border-blue-500",
    dotBg: "bg-blue-500 border-blue-500",
  },
  {
    id: "whatsapp",
    name: "WhatsApp",
    sub: "Share to WhatsApp Status",
    icon: FaWhatsapp,
    iconColor: "text-green-600",
    activeBg: "bg-green-50",
    activeBorder: "border-green-500",
    dotBg: "bg-green-500 border-green-500",
  },
];

function StoryShare() {
  const [selected, setSelected] = useState({
    instagram: true,
    facebook: false,
    whatsapp: true,
  });
  const [file, setFile] = useState(null);
  const [previewUrl, setPreviewUrl] = useState(null);
  const [dragOver, setDragOver] = useState(false);
  const [posting, setPosting] = useState(false);
  const [posted, setPosted] = useState(false);
  const [showDrafts, setShowDrafts] = useState(false);
  const [drafts, setDrafts] = useState(() => {
    try {
      return JSON.parse(localStorage.getItem("storyshare_drafts") || "[]");
    } catch {
      return [];
    }
  });
  const inputRef = useRef(null);

  const toggle = (platform) => {
    setSelected({ ...selected, [platform]: !selected[platform] });
  };

  const handleFile = (f) => {
    if (!f) return;
    setFile(f);
    setPreviewUrl(URL.createObjectURL(f));
    setPosted(false);
  };

  const removeFile = (e) => {
    e.preventDefault();
    e.stopPropagation();
    setFile(null);
    setPreviewUrl(null);
    if (inputRef.current) inputRef.current.value = "";
  };

  const saveDraft = () => {
    if (!file) {
      alert("Please add a photo or video before saving a draft.");
      return;
    }

    // Store the media as a data URL so the draft can be reopened later.
    const reader = new FileReader();
    reader.onload = () => {
      const draft = {
        id: Date.now(),
        name: file.name,
        type: file.type,
        media: reader.result,
        selected,
        createdAt: new Date().toLocaleString()
      };

      const updated = [draft, ...drafts].slice(0, 10);
      setDrafts(updated);
      localStorage.setItem("storyshare_drafts", JSON.stringify(updated));
      alert("Draft saved successfully!");
    };
    reader.readAsDataURL(file);
  };

  const loadDraft = (draft) => {
    setSelected(draft.selected || { instagram: true, facebook: false, whatsapp: true });
    setPreviewUrl(draft.media);
    setFile({
      name: draft.name,
      type: draft.type,
      size: 0
    });
    setShowDrafts(false);
    setPosted(false);
  };

  const deleteDraft = (id) => {
    const updated = drafts.filter((d) => d.id !== id);
    setDrafts(updated);
    localStorage.setItem("storyshare_drafts", JSON.stringify(updated));
  };

  const clearDrafts = () => {
    if (confirm("Delete all saved drafts?")) {
      setDrafts([]);
      localStorage.removeItem("storyshare_drafts");
    }
  };

  const activeCount = Object.values(selected).filter(Boolean).length;
  const canShare = file && activeCount > 0 && !posting;

  const handleShare = () => {
    if (!canShare) return;
    setPosting(true);
    setTimeout(() => {
      setPosting(false);
      setPosted(true);
      setTimeout(() => setPosted(false), 2500);
    }, 900);
  };

  const buttonLabel = !file
    ? "Add a photo or video first"
    : activeCount === 0
    ? "Pick at least one platform"
    : posting
    ? "Sharing…"
    : posted
    ? "Shared ✓"
    : "🚀 Share Story";

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-100 via-white to-pink-100 flex items-center justify-center p-6">
      <div className="w-full max-w-md bg-white rounded-3xl shadow-2xl overflow-hidden">

        {/* Header */}
        <div className="bg-gradient-to-r from-green-500 to-emerald-600 text-white p-6">
          <h1 className="text-3xl font-bold">Create Story</h1>
          <p className="text-sm opacity-90">
            Share your story across multiple platforms.
          </p>
          <button
            onClick={() => setShowDrafts(true)}
            className="mt-4 px-4 py-2 rounded-xl bg-white/20 hover:bg-white/30 transition text-sm font-semibold"
          >
            📝 My Drafts
          </button>
        </div>

        <div className="p-6">

          {/* Upload */}
          <label
            onDragOver={(e) => {
              e.preventDefault();
              setDragOver(true);
            }}
            onDragLeave={() => setDragOver(false)}
            onDrop={(e) => {
              e.preventDefault();
              setDragOver(false);
              handleFile(e.dataTransfer.files[0]);
            }}
            className={`relative border-2 border-dashed rounded-2xl h-48 flex flex-col items-center justify-center cursor-pointer transition overflow-hidden ${
              previewUrl ? "border-transparent" : ""
            } ${
              dragOver
                ? "border-green-500 bg-green-50"
                : "border-gray-300 hover:border-green-500"
            }`}
          >
            <input
              ref={inputRef}
              type="file"
              accept="image/*,video/*"
              className="hidden"
              onChange={(e) => handleFile(e.target.files[0])}
            />

            {!previewUrl && (
              <>
                <FaImage className="text-5xl text-gray-400 mb-3" />
                <p className="font-semibold text-gray-700">
                  Upload Story Image
                </p>
                <p className="text-gray-400 text-sm">JPG, PNG, MP4</p>
              </>
            )}

            {previewUrl && (
              <div className="absolute inset-0">
                {file?.type.startsWith("video") ? (
                  <video
                    src={previewUrl}
                    className="w-full h-full object-cover"
                    muted
                    autoPlay
                    loop
                    playsInline
                  />
                ) : (
                  <img
                    src={previewUrl}
                    alt="Story preview"
                    className="w-full h-full object-cover"
                  />
                )}
                <div className="absolute inset-0 bg-gradient-to-t from-black/70 via-transparent to-transparent" />
                <div className="absolute left-3 right-3 bottom-3 flex items-center gap-2">
                  <div className="w-6 h-6 rounded-full bg-white/90 flex items-center justify-center flex-shrink-0">
                    {file?.type.startsWith("video") ? (
                      <FaPlay className="text-gray-700" size={9} />
                    ) : (
                      <FaImage className="text-gray-700" size={10} />
                    )}
                  </div>
                  <span className="text-xs font-semibold text-white truncate">
                    {file?.name}
                  </span>
                </div>
                <button
                  onClick={removeFile}
                  className="absolute top-2.5 right-2.5 w-7 h-7 rounded-full bg-black/50 backdrop-blur text-white flex items-center justify-center hover:bg-black/70 transition"
                >
                  <FaTimes size={12} />
                </button>
              </div>
            )}
          </label>

          <h2 className="text-lg font-bold mt-7 mb-4">Share To</h2>

          {/* Platforms */}
          <div className="space-y-3">
            {PLATFORMS.map((p) => {
              const Icon = p.icon;
              const isActive = selected[p.id];
              return (
                <div
                  key={p.id}
                  onClick={() => toggle(p.id)}
                  className={`flex items-center justify-between p-4 rounded-2xl cursor-pointer transition border-2 ${
                    isActive
                      ? `${p.activeBg} ${p.activeBorder}`
                      : "bg-gray-100 border-transparent hover:border-gray-200"
                  }`}
                >
                  <div className="flex items-center gap-4">
                    <Icon className={`text-3xl ${p.iconColor}`} />
                    <div>
                      <h3 className="font-bold">{p.name}</h3>
                      <p className="text-sm text-gray-500">{p.sub}</p>
                    </div>
                  </div>

                  <div
                    className={`w-6 h-6 rounded-full border-2 flex items-center justify-center transition ${
                      isActive ? p.dotBg : "border-gray-400"
                    }`}
                  >
                    {isActive && <span className="text-white text-sm">✓</span>}
                  </div>
                </div>
              );
            })}
          </div>

          {/* Draft + Share Buttons */}
          <div className="mt-8 grid grid-cols-2 gap-3">
            <button
              disabled={!file}
              onClick={saveDraft}
              className={`py-4 rounded-2xl font-bold transition ${
                file
                  ? "bg-amber-100 text-amber-700 hover:bg-amber-200"
                  : "bg-gray-100 text-gray-400 cursor-not-allowed"
              }`}
            >
              💾 Save Draft
            </button>

            <button
              disabled={!canShare}
            onClick={handleShare}
            className={`mt-8 w-full py-4 rounded-2xl font-bold text-lg text-white transition ${
              canShare
                ? "bg-gradient-to-r from-green-500 to-emerald-600 hover:scale-[1.02] active:scale-[0.99]"
                : "bg-gray-300 cursor-not-allowed"
            }`}
          >
            {buttonLabel}
            </button>
          </div>

          <p className="text-center text-xs text-gray-400 mt-3">
            Stories stay live for 24 hours • Drafts are saved in your browser
          </p>

          {/* Drafts Modal */}
          {showDrafts && (
            <div className="fixed inset-0 z-50 bg-black/50 backdrop-blur-sm flex items-center justify-center p-4">
              <div className="w-full max-w-md bg-white rounded-3xl shadow-2xl overflow-hidden max-h-[85vh]">
                <div className="p-5 bg-gradient-to-r from-amber-400 to-orange-500 text-white flex items-center justify-between">
                  <div>
                    <h2 className="text-xl font-bold">📝 My Drafts</h2>
                    <p className="text-xs opacity-90">{drafts.length} saved draft(s)</p>
                  </div>
                  <button
                    onClick={() => setShowDrafts(false)}
                    className="w-9 h-9 rounded-full bg-white/20 hover:bg-white/30"
                  >
                    ✕
                  </button>
                </div>

                <div className="p-5 overflow-y-auto max-h-[65vh]">
                  {drafts.length === 0 ? (
                    <div className="text-center py-10 text-gray-400">
                      <div className="text-5xl mb-3">📂</div>
                      <p className="font-semibold text-gray-600">No drafts yet</p>
                      <p className="text-sm mt-1">Upload media and click Save Draft.</p>
                    </div>
                  ) : (
                    <div className="space-y-3">
                      {drafts.map((draft) => (
                        <div
                          key={draft.id}
                          className="border rounded-2xl p-3 flex gap-3 items-center"
                        >
                          <img
                            src={draft.media}
                            alt="Draft preview"
                            className="w-16 h-16 rounded-xl object-cover bg-gray-100"
                            onError={(e) => {
                              e.currentTarget.style.display = "none";
                            }}
                          />

                          <div className="flex-1 min-w-0">
                            <p className="font-semibold truncate">{draft.name}</p>
                            <p className="text-xs text-gray-400">{draft.createdAt}</p>
                            <div className="flex gap-2 mt-2">
                              <button
                                onClick={() => loadDraft(draft)}
                                className="px-3 py-1 rounded-lg bg-green-100 text-green-700 text-xs font-bold hover:bg-green-200"
                              >
                                Load
                              </button>
                              <button
                                onClick={() => deleteDraft(draft.id)}
                                className="px-3 py-1 rounded-lg bg-red-100 text-red-600 text-xs font-bold hover:bg-red-200"
                              >
                                Delete
                              </button>
                            </div>
                          </div>
                        </div>
                      ))}
                    </div>
                  )}

                  {drafts.length > 0 && (
                    <button
                      onClick={clearDrafts}
                      className="w-full mt-5 py-3 rounded-xl bg-red-50 text-red-600 font-semibold hover:bg-red-100"
                    >
                      🗑️ Delete All Drafts
                    </button>
                  )}
                </div>
              </div>
            </div>
          )}
        </div>
      </div>
    </div>
  );
}

ReactDOM.createRoot(document.getElementById("root")).render(<StoryShare />);
</script>

</body>
</html>
