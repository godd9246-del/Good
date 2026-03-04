# Good
Daily habits 
import React, { useState, useEffect } from "react"; import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button"; import { motion } from "framer-motion"; import { Input } from "@/components/ui/input";

/*

PWA SETUP INSTRUCTIONS

1️⃣ Create public/manifest.json with: { "name": "Daily Habit Tracker", "short_name": "Habits", "start_url": ".", "display": "standalone", "background_color": "#ffffff", "theme_color": "#16a34a", "icons": [ { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" }, { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" } ] }

2️⃣ Add this inside public/index.html <head>:

<link rel="manifest" href="/manifest.json" />
<meta name="theme-color" content="#16a34a" />3️⃣ Create public/sw.js with:

self.addEventListener("install", (event) => { event.waitUntil( caches.open("habit-tracker-v1").then((cache) => { return cache.addAll(["/"]); }) ); });

self.addEventListener("fetch", (event) => { event.respondWith( caches.match(event.request).then((response) => { return response || fetch(event.request); }) ); });

This makes it installable + offline ready. */

const defaultHabits = [ "Wake up at 5 AM", "Morning Run", "Drink 2L Water", "Healthy Meals", "Study / Skill Work", "No Junk Food", "Sleep before 11 PM", ];

export default function HabitTracker() { const [habits, setHabits] = useState([]); const [newHabit, setNewHabit] = useState("");

// Register Service Worker useEffect(() => { if ("serviceWorker" in navigator) { window.addEventListener("load", () => { navigator.serviceWorker.register("/sw.js"); }); } }, []);

// Load from localStorage useEffect(() => { const savedHabits = localStorage.getItem("daily-habits"); if (savedHabits) { setHabits(JSON.parse(savedHabits)); } else { setHabits( defaultHabits.map((habit) => ({ name: habit, completed: false })) ); } }, []);

// Save to localStorage useEffect(() => { if (habits.length > 0) { localStorage.setItem("daily-habits", JSON.stringify(habits)); } }, [habits]);

const toggleHabit = (index) => { const updated = [...habits]; updated[index].completed = !updated[index].completed; setHabits(updated); };

const addHabit = () => { if (newHabit.trim() === "") return; const updated = [...habits, { name: newHabit.trim(), completed: false }]; setHabits(updated); setNewHabit(""); };

const deleteHabit = (index) => { const updated = habits.filter((_, i) => i !== index); setHabits(updated); };

const resetHabits = () => { const resetData = defaultHabits.map((habit) => ({ name: habit, completed: false, })); setHabits(resetData); };

const completedCount = habits.filter((h) => h.completed).length; const progressPercentage = habits.length ? (completedCount / habits.length) * 100 : 0;

return ( <div className="min-h-screen bg-gradient-to-br from-slate-100 to-slate-200 p-6 flex items-center justify-center"> <Card className="w-full max-w-xl shadow-2xl rounded-2xl"> <CardContent className="p-6 space-y-6"> <div className="text-center space-y-2"> <h1 className="text-3xl font-bold">Daily Habit Tracker</h1> <p className="text-base text-gray-600"> Completed {completedCount} / {habits.length} today </p> </div>

{/* Progress Bar */}
      <div className="space-y-2">
        <div className="w-full h-4 bg-gray-200 rounded-2xl overflow-hidden">
          <motion.div
            className="h-4 bg-green-500 rounded-2xl"
            initial={{ width: 0 }}
            animate={{ width: `${progressPercentage}%` }}
            transition={{ duration: 0.6 }}
          />
        </div>
        <p className="text-sm text-gray-600 text-right">
          {Math.round(progressPercentage)}% Complete
        </p>
      </div>

      {/* Add Habit */}
      <div className="flex gap-2">
        <Input
          placeholder="Add new habit..."
          value={newHabit}
          onChange={(e) => setNewHabit(e.target.value)}
          onKeyDown={(e) => e.key === "Enter" && addHabit()}
          className="rounded-2xl"
        />
        <Button onClick={addHabit} className="rounded-2xl">
          Add
        </Button>
      </div>

      {/* Habit List */}
      <div className="space-y-3">
        {habits.map((habit, index) => (
          <motion.div
            key={index}
            whileTap={{ scale: 0.97 }}
            className={`flex items-center justify-between p-4 rounded-2xl border transition-all ${
              habit.completed
                ? "bg-green-100 border-green-400"
                : "bg-white"
            }`}
          >
            <span
              className={`text-base font-medium ${
                habit.completed ? "line-through text-gray-500" : ""
              }`}
            >
              {habit.name}
            </span>
            <div className="flex gap-2">
              <Button
                onClick={() => toggleHabit(index)}
                className="rounded-2xl"
              >
                {habit.completed ? "Undo" : "Done"}
              </Button>
              <Button
                onClick={() => deleteHabit(index)}
                variant="outline"
                className="rounded-2xl"
              >
                Delete
              </Button>
            </div>
          </motion.div>
        ))}
      </div>

      <div className="text-sm text-gray-600 pt-4 text-center">
        Installable PWA 🚀 | Offline Ready | Auto-Saves 💾
      </div>
    </CardContent>
  </Card>
</div>

); }
