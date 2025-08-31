# HAPPY-TEACHER-s-DAY-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Teachers' Day - Class 10</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:wght@400;600;700&family=Montserrat:wght@400;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; }
        .serif { font-family: 'Playfair Display', serif; }
        .montserrat { font-family: 'Montserrat', sans-serif; }
        .fade-in { animation: fadeIn 1.5s ease-out; }
        @keyframes fadeIn { from { opacity:0; transform:translateY(30px);} to { opacity:1; transform:translateY(0);} }
        .glass-card { background:rgba(255,255,255,0.1); backdrop-filter:blur(20px); border:1px solid rgba(255,255,255,0.2); }
        .hover-lift { transition:all 0.3s ease; }
        .hover-lift:hover { transform:translateY(-5px); box-shadow:0 20px 40px rgba(0,0,0,0.3); }
        canvas { border:4px solid #fff; border-radius:20px; box-shadow:0 8px 20px rgba(0,0,0,0.4); background:#111; max-width:100%; height:auto; }
    </style>
</head>
<body class="bg-gradient-to-br from-slate-900 via-purple-900 to-slate-900 min-h-screen text-white overflow-x-hidden">
    <div class="container mx-auto px-6 py-12 relative z-10">
        <!-- Header -->
        <header class="text-center mb-12 fade-in">
            <h1 class="text-4xl md:text-6xl font-bold bg-gradient-to-r from-yellow-400 to-orange-400 bg-clip-text text-transparent mb-6 serif">
                Happy Teachers' Day
            </h1>
            <p class="text-lg md:text-xl text-slate-300 font-medium tracking-wide">
                Presented by Akash Roy
            </p>
        </header>

        <!-- Audio Player FIRST -->
        <section class="text-center mb-12 fade-in">
            <div class="glass-card rounded-2xl p-8 mx-auto max-w-2xl shadow-2xl hover-lift">
                <h3 class="text-2xl font-semibold mb-8 text-slate-200 tracking-wide">🎶 Our Teachers' Day Song 🎶</h3>
                <div class="mb-8">
                    <audio controls class="w-full max-w-md mx-auto">
                        <!-- ✅ Google Drive Direct Link -->
                        <source src="https://docs.google.com/uc?export=open&id=1HhrQY3ybcUctAbycnokiMFKvdDDu4m-2" type="audio/mpeg">
                        Your browser does not support the audio element.
                    </audio>
                </div>
            </div>
        </section>

        <!-- Canvas Quote -->
        <section class="text-center mb-12 fade-in">
            <div class="flex justify-center">
                <canvas id="quoteCanvas" width="800" height="500"></canvas>
            </div>
        </section>

        <!-- Quote -->
        <section class="text-center mb-12 fade-in">
            <div class="glass-card rounded-2xl p-8 md:p-12 mx-auto max-w-4xl shadow-2xl hover-lift">
                <blockquote class="text-xl md:text-2xl font-medium leading-relaxed text-slate-100 serif">
                    "A teacher is not just a guide, but a light that makes our journey brighter. Thank you for your patience, love, and wisdom."
                </blockquote>
            </div>
        </section>

        <!-- Poem -->
        <section class="text-center mb-12 fade-in">
            <div class="glass-card rounded-2xl p-8 md:p-12 mx-auto max-w-4xl shadow-2xl hover-lift">
                <h3 class="text-2xl font-semibold mb-8 text-slate-200 tracking-wide">A Tribute in Verse</h3>
                <div class="text-lg md:text-xl leading-relaxed space-y-6 text-slate-100 serif">
                    <p class="font-medium italic">"You are the stars that shine bright in our lives,</p>
                    <p class="font-medium italic">Guiding us through the darkest nights.</p>
                    <p class="font-medium italic">Your patience, love, and wisdom inspire,</p>
                    <p class="font-medium italic">We're grateful for all that you do, and aspire."</p>
                </div>
            </div>
        </section>

        <!-- Final Message -->
        <section class="text-center fade-in">
            <div class="glass-card rounded-2xl p-8 md:p-12 mx-auto max-w-4xl shadow-2xl hover-lift">
                <p class="text-xl md:text-2xl font-semibold text-slate-100 leading-relaxed serif">
                    "Thank you, dear Teachers, for being our guiding stars."
                </p>
                <div class="mt-8 text-sm text-slate-400 tracking-wider">
                    WITH GRATITUDE & RESPECT
                </div>
            </div>
        </section>
    </div>

    <script>
        const canvas = document.getElementById("quoteCanvas");
        const ctx = canvas.getContext("2d");

        let gradient = ctx.createLinearGradient(0, 0, canvas.width, canvas.height);
        gradient.addColorStop(0, "#0f2027");
        gradient.addColorStop(0.5, "#203a43");
        gradient.addColorStop(1, "#2c5364");
        ctx.fillStyle = gradient;
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        ctx.font = "bold 42px Montserrat, sans-serif";
        ctx.fillStyle = "#ffd700";
        ctx.textAlign = "center";
        ctx.fillText("Happy Teachers' Day", canvas.width / 2, 100);

        ctx.font = "bold 28px Georgia, serif";
        ctx.fillStyle = "#ffffff";
        let quote = "“Teachers are the silent architects of tomorrow's world.”";
        ctx.fillText(quote, canvas.width / 2, 200);

        ctx.font = "20px Arial";
        ctx.fillStyle = "#ddd";
        ctx.fillText("- From Class 10", canvas.width / 2, 300);

        ctx.fillStyle = "#ffd700";
        ctx.font = "30px Arial";
        ctx.fillText("✨", 150, 150);
        ctx.fillText("✨", 650, 150);
        ctx.fillText("📚", 100, 400);
        ctx.fillText("🎓", 700, 400);
    </script>
</body>
</html>
