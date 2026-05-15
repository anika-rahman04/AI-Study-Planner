# AI-Study-Planner
This project is a desktop-based Study Planner application built using Python and Tkinter that helps users manage and schedule their study tasks efficiently.

import json
import pandas as pd
from datetime import datetime, timedelta
from sklearn.preprocessing import MinMaxScaler
import tkinter as tk
from tkinter import messagebox, ttk
import matplotlib.pyplot as plt

# ----------------------------
# DATA HANDLING
# ----------------------------

def load_tasks():
    try:
        with open("tasks.json", "r") as file:
            return json.load(file)
    except FileNotFoundError:
        return []

def save_tasks(task_list):
    with open("tasks.json", "w") as file:
        json.dump(task_list, file, indent=4)

# ----------------------------
# SCHEDULER
# ----------------------------

def create_schedule(task_list, available_hours):
    df = pd.DataFrame(task_list)
    if df.empty:
        return []

    scaler = MinMaxScaler()
    df['priority'] = scaler.fit_transform(df[['priority']])

    df = df.sort_values(by='priority', ascending=False)

    schedule = []
    start_time = datetime.now()

    for _, row in df.iterrows():
        if available_hours <= 0:
            break

        task_time = min(row['estimated_hours'], available_hours)
        end_time = start_time + timedelta(hours=task_time)

        schedule.append({
            "task": row['task'],
            "start": start_time.strftime('%Y-%m-%d %H:%M'),
            "end": end_time.strftime('%Y-%m-%d %H:%M'),
            "duration": task_time
        })

        available_hours -= task_time
        start_time = end_time

    return schedule

# ----------------------------
# GRAPH
# ----------------------------

def visualize_progress(task_list):
    df = pd.DataFrame(task_list)
    plt.figure(figsize=(8,5))
    plt.bar(df['task'], df['priority'])
    plt.title("Task Progress")
    plt.xticks(rotation=45)
    plt.tight_layout()
    plt.show()

# ----------------------------
# TOAST NOTIFICATION
# ----------------------------

def show_toast(msg, color="#2ecc71"):
    toast = tk.Toplevel()
    toast.overrideredirect(True)
    toast.geometry("300x60+800+200")
    toast.configure(bg=color)

    label = tk.Label(toast, text=msg, bg=color, fg="white", font=("Arial", 10, "bold"))
    label.pack(expand=True, fill="both")

    toast.after(2000, toast.destroy)

# ----------------------------
# BUTTON FLASH
# ----------------------------

def flash(btn):
    original = btn.cget("bg")
    btn.config(bg="yellow")
    btn.after(150, lambda: btn.config(bg=original))

def wrap(btn, func):
    def inner():
        flash(btn)
        func()
    return inner

# ----------------------------
# ADD TASK
# ----------------------------

def add_task():
    try:
        task = entry_task.get()
        hours = float(entry_hours.get())
        priority = int(entry_priority.get())
    except ValueError:
        messagebox.showerror("Error", "Invalid input")
        return

    task_list = load_tasks()
    task_list.append({
        "task": task,
        "estimated_hours": hours,
        "priority": priority
    })
    save_tasks(task_list)

    show_toast(f"Task Added: {task}")

# ----------------------------
# MARK DONE
# ----------------------------

def mark_done():
    task = entry_done.get().strip()
    task_list = load_tasks()

    updated = [t for t in task_list if t['task'] != task]

    if len(updated) != len(task_list):
        save_tasks(updated)
        show_toast(f"Completed: {task}")
    else:
        show_toast("Task not found", "#e74c3c")

# ----------------------------
# SHOW PROGRESS
# ----------------------------

def show_progress():
    task_list = load_tasks()
    if task_list:
        visualize_progress(task_list)
    else:
        show_toast("No tasks available", "#e74c3c")

# ----------------------------
# ✨ ANIMATED STUDY PLAN (YOUR REQUEST)
# ----------------------------

def generate_plan():
    try:
        available_hours = float(entry_available.get())
    except ValueError:
        messagebox.showerror("Error", "Enter valid hours")
        return

    task_list = load_tasks()
    schedule = create_schedule(task_list, available_hours)

    if not schedule:
        show_toast("No tasks found", "#e74c3c")
        return

    # ----------------------------
    # Animated popup window
    # ----------------------------
    win = tk.Toplevel()
    win.title("Your Study Plan")
    win.geometry("450x350")

    text_box = tk.Text(win, font=("Arial", 10))
    text_box.pack(expand=True, fill="both")

    text_box.insert("end", "Generating your smart study plan...\n\n")
    text_box.update()

    def animate(index=0):
        if index < len(schedule):
            item = schedule[index]
            line = f"{item['task']} → {item['start']} to {item['end']} ({item['duration']} hrs)\n"

            text_box.insert("end", line)
            text_box.see("end")
            text_box.update()

            win.after(400, lambda: animate(index + 1))
        else:
            text_box.insert("end", "\n✔ Plan Ready!")
            show_toast("Study Plan Generated")

    win.after(500, animate)

# ----------------------------
# UI
# ----------------------------

root = tk.Tk()
root.title("AI Study Planner")
root.geometry("420x450")

ttk.Label(root, text="Task Name").pack()
entry_task = ttk.Entry(root)
entry_task.pack()

ttk.Label(root, text="Estimated Hours").pack()
entry_hours = ttk.Entry(root)
entry_hours.pack()

ttk.Label(root, text="Priority (1-10)").pack()
entry_priority = ttk.Entry(root)
entry_priority.pack()

btn_add = tk.Button(root, text="Add Task")
btn_add.pack(pady=5)

ttk.Label(root, text="Available Hours").pack()
entry_available = ttk.Entry(root)
entry_available.pack()

btn_plan = tk.Button(root, text="Generate Plan")
btn_plan.pack(pady=5)

ttk.Label(root, text="Completed Task").pack()
entry_done = ttk.Entry(root)
entry_done.pack()

btn_done = tk.Button(root, text="Mark Done")
btn_done.pack(pady=5)

btn_progress = tk.Button(root, text="Show Progress")
btn_progress.pack(pady=10)

# BUTTON BINDING (IMPORTANT FIX)
btn_add.config(command=wrap(btn_add, add_task))
btn_plan.config(command=wrap(btn_plan, generate_plan))
btn_done.config(command=wrap(btn_done, mark_done))
btn_progress.config(command=wrap(btn_progress, show_progress))

root.mainloop()
