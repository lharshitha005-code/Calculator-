import tkinter as tk

def press(key):
    entry_var.set(entry_var.get() + str(key))

def clear():
    entry_var.set("")

def calculate():
    try:
        result = str(eval(entry_var.get()))
        entry_var.set(result)
    except:
        entry_var.set("Error")

root = tk.Tk()
root.title("Simple Calculator")
root.geometry("300x400")

entry_var = tk.StringVar()

entry = tk.Entry(root, textvariable=entry_var, font=("Arial", 18), bd=10, relief="ridge", justify="right")
entry.pack(fill="both", ipadx=8, pady=10)

buttons = [
    ['7', '8', '9', '/'],
    ['4', '5', '6', '*'],
    ['1', '2', '3', '-'],
    ['0', '.', '=', '+']
]

for row in buttons:
    frame = tk.Frame(root)
    frame.pack(expand=True, fill="both")
    for btn in row:
        action = lambda x=btn: press(x) if x != "=" else calculate()
        tk.Button(frame, text=btn, height=2, width=5, font=("Arial", 16),
                  command=action).pack(side="left", expand=True, fill="both")

tk.Button(root, text="Clear", height=2, width=5, font=("Arial", 16), command=clear).pack(expand=True, fill="both")

root.mainloop()


