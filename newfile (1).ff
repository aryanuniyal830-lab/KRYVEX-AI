
import os
import json
import threading
import requests
from datetime import datetime

from kivy.app import App
from kivy.clock import Clock
from kivy.metrics import dp
from kivy.core.window import Window

from kivy.uix.screenmanager import ScreenManager, Screen, FadeTransition
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.anchorlayout import AnchorLayout
from kivy.uix.gridlayout import GridLayout
from kivy.uix.scrollview import ScrollView
from kivy.uix.label import Label
from kivy.uix.button import Button
from kivy.uix.textinput import TextInput
from kivy.uix.widget import Widget

from kivy.graphics import Color, RoundedRectangle, Ellipse


# COLORS
BG = (0.025, 0.025, 0.055, 1)
PANEL = (0.085, 0.075, 0.14, 1)
PURPLE = (0.58, 0.38, 1, 1)
WHITE = (0.96, 0.96, 1, 1)
GREY = (0.60, 0.61, 0.72, 1)
GREEN = (0.12, 0.85, 0.48, 1)

# LOCAL AI SERVER
API_URL = "http://127.0.0.1:8080/v1/chat/completions"

Window.clearcolor = BG
Window.softinput_mode = "resize"


# ROUNDED BACKGROUND
def rounded(widget, color, radius=18):

    with widget.canvas.before:
        Color(*color)
        shape = RoundedRectangle(
            pos=widget.pos,
            size=widget.size,
            radius=[dp(radius)]
        )

    def update(*args):
        shape.pos = widget.pos
        shape.size = widget.size

    widget.bind(pos=update, size=update)


# LOGO
class Logo(BoxLayout):

    def __init__(self, **kwargs):

        super().__init__(
            orientation="vertical",
            size_hint=(None, None),
            size=(dp(94), dp(94)),
            **kwargs
        )

        with self.canvas.before:
            Color(0.23, 0.14, 0.48, 1)
            self.circle = Ellipse(
                pos=self.pos,
                size=self.size
            )

        def update(*args):
            self.circle.pos = self.pos
            self.circle.size = self.size

        self.bind(pos=update, size=update)

        self.add_widget(Label(
            text="K",
            font_size=dp(54),
            bold=True,
            color=WHITE
        ))


# MAIN APP
class KryvexAI(App):

    def build(self):

        self.title = "KRYVEX AI"

        self.history_file = os.path.join(
            self.user_data_dir,
            "kryvex_history.json"
        )

        self.history = self.load_history()

        self.chat_context = []
        self.waiting = False

        self.manager = ScreenManager(
            transition=FadeTransition(duration=0.6)
        )

        self.create_splash()
        self.create_chat()

        Clock.schedule_once(self.open_chat, 2.5)

        return self.manager

    # SPLASH SCREEN
    def create_splash(self):

        screen = Screen(name="splash")

        layout = BoxLayout(
            orientation="vertical",
            padding=[dp(25), dp(20)],
            spacing=dp(12)
        )

        layout.add_widget(Widget(size_hint_y=0.6))

        layout.add_widget(Label(
            text="[color=#A78BFA]✦[/color]  NEXT GENERATION",
            markup=True,
            font_size=dp(13),
            color=GREY,
            size_hint_y=None,
            height=dp(35)
        ))

        logo_area = AnchorLayout(
            anchor_x="center",
            size_hint_y=None,
            height=dp(115)
        )

        logo_area.add_widget(Logo())
        layout.add_widget(logo_area)

        layout.add_widget(Widget(size_hint_y=0.12))

        layout.add_widget(Label(
            text="[b]KRYVEX AI[/b]",
            markup=True,
            font_size=dp(43),
            color=WHITE,
            size_hint_y=None,
            height=dp(65)
        ))

        layout.add_widget(Label(
            text="Intelligence. Beyond Limits.",
            font_size=dp(16),
            color=GREY,
            size_hint_y=None,
            height=dp(35)
        ))

        layout.add_widget(Widget(size_hint_y=0.25))

        status = BoxLayout(
            size_hint=(None, None),
            size=(dp(175), dp(43))
        )

        rounded(status, (0.07, 0.16, 0.13, 1), 25)

        status.add_widget(Label(
            text="●  OFFLINE AI",
            font_size=dp(14),
            bold=True,
            color=GREEN
        ))

        status_area = AnchorLayout(
            anchor_x="center",
            size_hint_y=None,
            height=dp(48)
        )

        status_area.add_widget(status)
        layout.add_widget(status_area)

        layout.add_widget(Widget(size_hint_y=0.65))

        layout.add_widget(Label(
            text="YOUR PERSONAL AI ASSISTANT",
            font_size=dp(13),
            color=GREY,
            size_hint_y=None,
            height=dp(30)
        ))

        layout.add_widget(Label(
            text="POWERED BY KRYVEX",
            font_size=dp(12),
            color=PURPLE,
            size_hint_y=None,
            height=dp(28)
        ))

        layout.add_widget(Widget(size_hint_y=0.25))

        screen.add_widget(layout)
        self.manager.add_widget(screen)

    # CHAT SCREEN
    def create_chat(self):

        screen = Screen(name="chat")

        main = BoxLayout(
            orientation="vertical",
            padding=dp(13),
            spacing=dp(11)
        )

        header = BoxLayout(
            orientation="vertical",
            size_hint_y=None,
            height=dp(85)
        )

        header.add_widget(Label(
            text="[b]WELCOME TO KRYVEX[/b]",
            markup=True,
            font_size=dp(23),
            color=PURPLE
        ))

        header.add_widget(Label(
            text="Your Personal AI Assistant",
            font_size=dp(12),
            color=GREY
        ))

        main.add_widget(header)

        main.add_widget(Label(
            text="● LOCAL AI MODE",
            font_size=dp(11),
            color=GREEN,
            size_hint_y=None,
            height=dp(28)
        ))

        self.scroll = ScrollView(
            do_scroll_x=False,
            bar_width=dp(3)
        )

        self.messages = GridLayout(
            cols=1,
            spacing=dp(12),
            padding=dp(5),
            size_hint_y=None
        )

        self.messages.bind(
            minimum_height=self.messages.setter("height")
        )

        self.scroll.add_widget(self.messages)
        main.add_widget(self.scroll)

        self.add_message(
            "Namaste! Welcome to KRYVEX AI.\n\n"
            "Main tumhara personal AI assistant hoon.\n"
            "Aaj main tumhari kya help kar sakta hoon?"
        )

        bottom = BoxLayout(
            size_hint_y=None,
            height=dp(60),
            spacing=dp(8)
        )

        self.input_box = TextInput(
            hint_text="Ask KRYVEX AI...",
            multiline=False,
            font_size=dp(15),
            padding=[dp(12), dp(17)],
            background_normal="",
            background_active="",
            background_color=PANEL,
            foreground_color=WHITE,
            hint_text_color=GREY,
            cursor_color=PURPLE
        )

        self.input_box.bind(
            on_text_validate=lambda x: self.send()
        )

        bottom.add_widget(self.input_box)

        self.send_button = Button(
            text="➤",
            font_size=dp(25),
            color=WHITE,
            background_normal="",
            background_color=PURPLE,
            size_hint_x=None,
            width=dp(62)
        )

        self.send_button.bind(
            on_release=lambda x: self.send()
        )

        bottom.add_widget(self.send_button)

        main.add_widget(bottom)

        main.add_widget(Label(
            text="POWERED BY KRYVEX AI",
            color=GREY,
            font_size=dp(10),
            size_hint_y=None,
            height=dp(22)
        ))

        screen.add_widget(main)
        self.manager.add_widget(screen)

    # OPEN CHAT
    def open_chat(self, dt):
        self.manager.current = "chat"

    # ADD MESSAGE
    def add_message(self, text, user=False):

        bubble = BoxLayout(
            orientation="vertical",
            padding=dp(12),
            spacing=dp(6),
            size_hint_y=None
        )

        color = (
            (0.18, 0.12, 0.31, 1)
            if user else PANEL
        )

        rounded(bubble, color, 17)

        title = Label(
            text="YOU" if user else "KRYVEX AI",
            color=PURPLE,
            font_size=dp(12),
            bold=True,
            size_hint_y=None,
            height=dp(22),
            halign="left"
        )

        message = Label(
            text=str(text),
            color=WHITE,
            font_size=dp(15),
            halign="left",
            valign="top",
            size_hint_y=None
        )

        message.bind(
            width=lambda obj, width:
            setattr(obj, "text_size", (width, None))
        )

        def resize(obj, size):
            obj.height = size[1]
            bubble.height = size[1] + dp(43)

        message.bind(texture_size=resize)

        bubble.add_widget(title)
        bubble.add_widget(message)

        self.messages.add_widget(bubble)

        Clock.schedule_once(
            lambda dt: setattr(self.scroll, "scroll_y", 0),
            0.2
        )

        return message

    # SEND MESSAGE
    def send(self):

        if self.waiting:
            return

        question = self.input_box.text.strip()

        if not question:
            return

        self.input_box.text = ""

        self.add_message(question, True)

        self.waiting = True
        self.send_button.disabled = True

        loading_label = self.add_message(
            "KRYVEX THINKING..."
        )

        # BACKGROUND THREAD
        threading.Thread(
            target=self.ask_ai,
            args=(question, loading_label),
            daemon=True
        ).start()

    # CONNECT TO QWEN AI
    def ask_ai(self, question, loading_label):

        try:

            messages = [
                {
                    "role": "system",
                    "content": (
                        "You are KRYVEX AI, a helpful personal "
                        "assistant. Reply clearly and accurately. "
                        "Understand Hindi and English. "
                        "If the user asks in Hindi, reply in Hindi. "
                        "Keep answers easy to understand."
                    )
                }
            ]

            messages.extend(self.chat_context[-10:])

            messages.append({
                "role": "user",
                "content": question
            })

            data = {
                "messages": messages,
                "temperature": 0.7,
                "max_tokens": 256,
                "stream": False
            }

            response = requests.post(
                API_URL,
                json=data,
                timeout=180
            )

            response.raise_for_status()

            result = response.json()

            answer = result["choices"][0]["message"]["content"]

            if not answer:
                answer = "AI ne khaali jawab diya. Dobara poochho."

            self.chat_context.append({
                "role": "user",
                "content": question
            })

            self.chat_context.append({
                "role": "assistant",
                "content": answer
            })

            self.history.insert(0, {
                "question": question,
                "answer": answer,
                "time": datetime.now().strftime(
                    "%d-%m-%Y %I:%M %p"
                )
            })

            self.save_history()

            Clock.schedule_once(
                lambda dt: self.finish_answer(
                    loading_label, answer
                )
            )

        except requests.exceptions.ConnectionError:

            error = (
                "AI server se connection nahi ho raha.\n\n"
                "Termux check karo. Kya llama-server "
                "abhi bhi chal raha hai?"
            )

            Clock.schedule_once(
                lambda dt: self.finish_answer(
                    loading_label, error
                )
            )

        except requests.exceptions.Timeout:

            error = (
                "AI ko jawab dene mein bahut samay lag raha hai.\n"
                "Dobara try karo."
            )

            Clock.schedule_once(
                lambda dt: self.finish_answer(
                    loading_label, error
                )
            )

        except Exception as e:

            error = "AI Error: " + str(e)

            Clock.schedule_once(
                lambda dt: self.finish_answer(
                    loading_label, error
                )
            )

    # DISPLAY AI ANSWER
    def finish_answer(self, loading_label, answer):

        loading_label.text = str(answer)

        self.waiting = False
        self.send_button.disabled = False

        Clock.schedule_once(
            lambda dt: setattr(self.scroll, "scroll_y", 0),
            0.2
        )

    # LOAD HISTORY
    def load_history(self):

        try:
            with open(
                self.history_file,
                "r",
                encoding="utf-8"
            ) as f:

                data = json.load(f)

                return data if isinstance(data, list) else []

        except (OSError, ValueError, TypeError):
            return []

    # SAVE HISTORY
    def save_history(self):

        try:
            with open(
                self.history_file,
                "w",
                encoding="utf-8"
            ) as f:

                json.dump(
                    self.history,
                    f,
                    ensure_ascii=False,
                    indent=2
                )

        except (OSError, TypeError) as error:
            print("History error:", error)


if __name__ == "__main__":
    KryvexAI().run()
