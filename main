import tkinter as tk
from tkinter import messagebox
import os  
import shutil
from tkinter import filedialog
import subprocess
import zipfile
import webbrowser

mod_folder = "mods"


class ModManager: 
    def __init__(self, root):
        self.root = root
        self.root.title("L3ys Mod Manager")
        self.root.geometry("700x500")
        self.root.configure(bg="#1e1e1e")

        self.game_folder = ""

        title = tk.Label(self.root, text="L3ys Mod Manager", font=("Helvetica", 16, 'bold'), bg ="#1e1e1e", fg="white")
        title.pack(pady=10)

        self.mod_list = tk.Listbox(root, bg="#252526", fg="white", font=("Helvetica", 12), selectbackground="#0078D7", selectforeground="white")
        self.mod_list.pack(fill=tk.BOTH, expand=True, padx=20, pady=20)

        self.load_mods()

        button_frame = tk.Frame(root, bg="#1e1e1e")  
        button_frame.pack(pady=10)

        tk.Button(button_frame, text="Enable", command=self.enable_mod).grid(row=0, column=3, padx=5)
        tk.Button(button_frame, text="Remove All Mods", command=self.disable_mod).grid(row=0, column=6, padx=5)
        tk.Button(button_frame, text="Refresh", command=self.refresh_mods).grid(row=0, column=4, padx=5)
        tk.Button(button_frame, text="Launch Game", command=self.launch_game).grid(row=0, column=5, padx=5)
        tk.Button(button_frame, text="Choose Game Folder", command=self.choose_game_folder).grid(row=0, column=0, padx=5)
        tk.Button(button_frame, text="Import Mod", command=self.install_mod).grid(row=0, column=1, padx=5)
        tk.Button(button_frame, text="Copy To Use Mods", command=self.copy_launch_options).grid(row=0, column=2, padx=5)

    def load_mods(self):
        self.mod_list.delete(0, tk.END)

        if not os.path.exists(mod_folder):
            os.makedirs(mod_folder)

        for mod in os.listdir(mod_folder):
            self.mod_list.insert(tk.END, mod)

    def enable_mod(self):
        if not self.game_folder:
            messagebox.showwarning("Warning", "Please select the Just Cause 3 root folder.")
            return
        
        selected = self.mod_list.curselection()

        if not selected:
            messagebox.showwarning("Warning", "Please select a mod to enable.")
            return

        mod_name = self.mod_list.get(selected)

        source = os.path.join(mod_folder, mod_name, 'dropzone')

        destination = os.path.join(self.game_folder, 'dropzone')

        os.makedirs(destination, exist_ok=True)

        shutil.copytree(source, destination, dirs_exist_ok=True)

        messagebox.showinfo("Active", f"Mod '{mod_name}' has been enabled.")

    def disable_mod(self):
        selected = self.mod_list.curselection()

        if not selected:
            messagebox.showwarning("Warning", "Please select a mod to disable.")
            return

        mod_name = self.mod_list.get(selected)

        destination = os.path.join(self.game_folder, 'dropzone')

        if os.path.exists(destination):
            shutil.rmtree(destination)

            os.makedirs(destination)

        messagebox.showinfo("Inactive", f"Mod '{mod_name}' has been disabled.")

    def refresh_mods(self):
        self.load_mods()
        messagebox.showinfo("Refreshed", "All mods have been refreshed.")

    def choose_game_folder(self):
        folder = filedialog.askdirectory(title="Select Just Cause 3 Root Folder")

        if folder:
            self.game_folder = folder
            self.create_steam_shortcut()

            messagebox.showinfo("Folder Found", f"Game folder set to: {self.game_folder}")

    def launch_game(self):
        webbrowser.open("steam://rungameid/225540")
       

    def install_mod(self):
        mod_file = filedialog.askopenfilename(title="Select Mod File", filetypes=[("Zip Files", "*.zip")])

        if not mod_file:
            return

        name = os.path.splitext(os.path.basename(mod_file))[0]

        newName = os.path.join(mod_folder, name)

        os.makedirs(newName, exist_ok=True)

        with zipfile.ZipFile(mod_file, 'r') as zip_ref:
            zip_ref.extractall(newName)

        self.load_mods()
        messagebox.showinfo("Completed", f"'{os.path.basename(mod_file)}' has been installed.")
   

    def copy_launch_options(self):
        options = '--vfs-fs dropzone --vfs-archive patch_win64 --vfs-archive archives_win64 --vfs-archive dlc_win64 --vfs-fs'

        self.root.clipboard_clear()
        self.root.clipboard_append(options)

    
        

        

root = tk.Tk()
app = ModManager(root)
root.mainloop()