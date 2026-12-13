# discord-quick-send

<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Discord Quick Send</title>
<style>
body {
  background:#17191f;
  color:white;
  font-family:Arial,sans-serif;
  padding:20px;
}
h1 {text-align:center;}
input,textarea,button {
  box-sizing:border-box;
  width:100%;
  padding:13px;
  margin:6px 0;
  border:0;
  border-radius:10px;
  font-size:16px;
}
input,textarea {background:#292d36;color:white;}
button {
  background:#5865f2;
  color:white;
  font-weight:bold;
}
.send {background:#3ba55d;}
.delete {background:#ed4245;}
.card {
  background:#22252d;
  padding:14px;
  border-radius:14px;
  margin:14px 0;
}
</style>
</head>
<body>

<h1>Discord Quick Send</h1>

<div class="card">
<h3>ボタンを追加</h3>
<input id="name" placeholder="ボタンの名前">
<textarea id="message" placeholder="送信する文章"></textarea>
<button onclick="addButton()">＋ ボタンを追加</button>
</div>

<div id="buttons"></div>

<script>
let items = JSON.parse(
 localStorage.getItem("discordItems") || "[]"
);

function save() {
 localStorage.setItem("discordItems",JSON.stringify(items));
 render();
}

function addButton() {
 const name=document.getElementById("name").value.trim();
 const message=document.getElementById("message").value.trim();
 if(!name || !message) {
  alert("名前と文章を入力してね！");
  return;
 }
 items.push({name,message});
 document.getElementById("name").value="";
 document.getElementById("message").value="";
 save();
}

function render() {
 const area=document.getElementById("buttons");
 area.innerHTML="";
 items.forEach((item,i)=>{
  const card=document.createElement("div");
  card.className="card";

  const title=document.createElement("h3");
  title.textContent=item.name;

  const send=document.createElement("button");
  send.className="send";
  send.textContent="文章をコピー";
  send.onclick=()=>{
   navigator.clipboard.writeText(item.message)
   .then(()=>alert("コピーしたよ！"));
  };

  const edit=document.createElement("button");
  edit.textContent="編集";
  edit.onclick=()=>{
   const n=prompt("ボタン名",item.name);
   if(n===null)return;
   const m=prompt("送信文章",item.message);
   if(m===null)return;
   if(n.trim() && m.trim()){
    items[i]={name:n.trim(),message:m.trim()};
    save();
   }
  };

  const del=document.createElement("button");
  del.className="delete";
  del.textContent="削除";
  del.onclick=()=>{
   if(confirm("削除する？")){
    items.splice(i,1);
    save();
   }
  };

  card.append(title,send,edit,del);
  area.appendChild(card);
 });
}
render();
</script>
</body>
</html>
