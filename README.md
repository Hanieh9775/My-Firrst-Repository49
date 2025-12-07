import openai
from flask import Flask, request, render_template_string

app = Flask(__name__)
openai.api_key = "YOUR_API_KEY_HERE"

conversation_memory = []

HTML = """
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>AI Chatbot with Memory</title>
<style>
    body { font-family: Arial, sans-serif; background: #f5f5f5; padding: 40px; }
    .box {
        background: white; width: 750px; margin: auto; padding: 30px;
        border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    }
    textarea {
        width: 100%; height: 140px; padding: 12px;
        border: 1px solid #ccc; border-radius: 8px; resize: none;
    }
    button {
        padding: 14px 22px; background: #007bff; color: white; border: none;
        border-radius: 8px; cursor: pointer; margin-top: 10px;
    }
    button:hover { background: #005ccc; }
    .chat-block {
        background: #eef3ff; padding: 15px; margin-top: 20px;
        border-radius: 8px; white-space: pre-wrap;
    }
</style>
</head>
<body>
    <div class="box">
        <h1>AI Chatbot with Memory</h1>
        <form method="POST">
            <textarea name="message" placeholder="Type your message here..." required></textarea>
            <button type="submit">Send</button>
        </form>

        {% if reply %}
            <div class="chat-block">
                <strong>AI Response:</strong><br>
                {{ reply }}
            </div>
        {% endif %}
    </div>
</body>
</html>
"""

def generate_reply(user_message):
    conversation_memory.append({"role": "user", "content": user_message})

    response = openai.ChatCompletion.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": "You are an intelligent AI assistant. Respond clearly."}
        ] + conversation_memory
    )

    ai_reply = response["choices"][0]["message"]["content"]
    conversation_memory.append({"role": "assistant", "content": ai_reply})
    return ai_reply

@app.route("/", methods=["GET", "POST"])
def home():
    reply = None

    if request.method == "POST":
        user_message = request.form["message"]
        reply = generate_reply(user_message)

    return render_template_string(HTML, reply=reply)

if __name__ == "__main__":
    app.run(debug=True)
