<template>
  <div class="main_width info_container">
    <div class="index_info">
      <table>
        <tbody>
          <tr>
            <td>
              <span style="cursor: pointer" @click="SwitchFilenameInput"
                >文档</span
              >
            </td>
            <td>
              【<!--
              --><a
                v-if="!activeFilenameInput"
                class="hide_link"
                ref="filename"
                @click.prevent="$emit('direct', filename)"
                :href="'?n=' + filename"
                :data-exist="loading || indexItem != null"
                >{{ filename }}</a
              ><!--
              --><input
                ref="filename_input"
                v-model="filenameInput"
                @focus="$event.target.select()"
                @keyup.enter="$emit('direct', filenameInput.trim())"
                class="filename_input"
                type="text"
                v-if="activeFilenameInput"
              /><!--               
              -->】;<span class="article_log">{{ log }}</span>
            </td>
          </tr>
          <tr v-if="indexItem && indexItem.title">
            <td>标题:</td>
            <td>{{ indexItem.title }}</td>
          </tr>
          <tr v-if="indexItem && indexItem.tags.length > 0">
            <td>标签:</td>
            <td>
              <div
                class="tag"
                v-for="tag in indexItem.tags"
                :key="tag"
                @click.stop="$emit('tag', { name: tag, index: indexItem })"
              >
                {{ tag }}
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    <p class="password_zone" :data-display="waitPassword">
      加密内容：<input
        @keyup.enter="TryLoadEncrypted(passwordInput)"
        v-model="passwordInput"
        class="password_input"
        type="text"
      />
    </p>
  </div>
  <article
    :data-mode="mode"
    class="main_width"
    v-html="renderedContent"
    ref="article"
  ></article>
  <div class="footer main_width">
    <div>
      ©<span> Aeroblast </span><br /><a href="./"> Home </a>|<a href="?n=about">
        About
      </a>
    </div>
  </div>
</template>
<script>
import { TryGetDate } from "../utils.js";
import { CryptoJS } from "../lib/aes.js";
import {
  RetroFilter_ApplyToImages,
  RetroFilter_ApplyToVideos,
} from "./RetroFilter.js";

export default {
  name: "Atxt-Article",
  emits: ["tag", "loaded", "direct"],
  props: { password: String, indexItem: Object },
  data() {
    return {
      filename: "",
      filenameInput: "",
      renderedContent: "加载中……",
      waitPassword: false,
      log: "",
      activeFilenameInput: false,
      rawText: "",
      passwordInput: "",
      mode: "",
      toc: null,
      loading: true,
    };
  },
  computed: {},
  methods: {
    async Read(filename) {
      console.log("Load " + filename);
      this.filename = filename;
      this.filenameInput = filename;
      this.renderedContent = "加载中……";
      this.waitPassword = false;
      this.log = "";
      this.activeFilenameInput = false;
      this.rawText = "";
      this.passwordInput = "";
      this.mode = "";
      this.loading = true;
      let r = await fetch(textRoot + filename + ".atxt");
      if (r.status != 200) {
        this.renderedContent =
          "文档【" +
          filename +
          "】无法加载。<br>" +
          r.status +
          ": " +
          r.statusText;
        this.loading = false;
        return;
      }
      this.rawText = await r.text();

      if (this.rawText.startsWith("ENCRYPTED")) {
        this.renderedContent = "等待输入密码……";
        this.waitPassword = true;
        this.rawText = this.rawText.split("\n")[1].replace("\r", "");
        if (this.password) {
          this.TryLoadEncrypted(this.password);
        }
        this.loading = false;
        return;
      }
      this.LoadContent(this.rawText);
      this.loading = false;
    },
    LoadContent(content) {
      if (typeof content == "string") {
        content = content.replaceAll("\r", "").split("\n");
      }
      let settings = content[0];
      if (settings == "#mode:tech") {
        this.mode = "tech";
      }

      const { text, toc } = RenderContent(content, this.filename);
      this.renderedContent = text;
      if (toc.children.length == 0) {
        this.toc = null;
      } else {
        this.toc = toc;
      }
      this.$nextTick(() => {
        const codeBlocks = this.$refs.article.querySelectorAll("code");
        if (codeBlocks.length > 0) {
          (async () => {
            const hljs = (await import("highlight.js/lib/common")).default;
            const lang_dos = (await import("highlight.js/lib/languages/dos"))
              .default;
            hljs.registerLanguage("dos", lang_dos);
            codeBlocks.forEach((block) => {
              hljs.highlightElement(block);
            });
          })();
        }

        let vm = this;
        let inlineTags = this.$refs.article.getElementsByClassName("tag");
        for (let inlineTag of inlineTags) {
          inlineTag.onclick = function (e) {
            vm.$emit("tag", { name: inlineTag.innerText, index: vm.indexItem });
            e.stopPropagation();
          };
        }
        RetroFilter_ApplyToImages("img.retro");
        RetroFilter_ApplyToVideos("video.retro");

        const tables = this.$refs.article.querySelectorAll("table");
        for (const table of tables) {
          AttachTableSort(table);
        }
      });
      this.$emit("loaded", { toc: this.toc });
    },
    TryLoadEncrypted(password) {
      let de = this.TryDecrypt(this.rawText, password);
      if (de) {
        this.waitPassword = false;
        this.LoadContent(de);
      }
    },
    TryDecrypt(encrypted, password) {
      try {
        let r = CryptoJS.AES.decrypt(encrypted, password)
          .toString(CryptoJS.enc.Utf8)
          .split("\n");
        if (r.shift() == password) {
          console.log("decrypt success");
          this.log += "解密成功；";
          return r;
        } else {
          console.log("decrypt fail");
          return null;
        }
      } catch (err) {
        console.log("decrypt fail");
        return null;
      }
    },
    SwitchFilenameInput() {
      this.activeFilenameInput = !this.activeFilenameInput;
      if (this.activeFilenameInput) {
        this.$nextTick(() => {
          const input = this.$refs.filename_input;
          input.focus();
        });
      }
    },
  },

  mounted() {
    if (this.indexItem) {
      this.Read(this.indexItem.filename);
    }
  },
};

const atxtTitleRegex = [/^#title:(.*)/, "<p class='title0'>$1</p>"];

const atxtLeveledBlockRegex = [
  /^#h([1-6]):(.*)/,
  "<h$1>$2</h$1><div class='leveled-block h$1block'>",
];

const atxtBlockEndRegexList = [
  [/^#\/(quote)/, "</div>"],
  [/^#\/(spoiler)/, "</div>"],
];
const atxtBlockRegexList = [
  [
    /^#(spoiler)/,
    "<div class='spoiler'><div onclick='SpoilerShift(this)' title='该块可能包含剧透内容'>Spoiler</div>",
  ],

  [/^#(quote)$/, "<div class='quote'>"],
];
const atxtRegexList = [
  [/\[color=(.*?)\](.*?)\[\/color\]/, '<span style="color:$1">$2</span>'],
  [/\[img\](.*?)\[\/img\]/, "<img class='aimg' src='" + imageRoot + "$1'>"],
  [
    /\[img=(.*?),(.*?)\](.*?)\[\/img\]/,
    "<img class='aimg' style='width:$1;height:$2' src='" + imageRoot + "$3'>",
  ],
  [/\[b\](.*?)\[\/b\]/, "<b>$1</b>"],
  [/\[ruby=(.*?)\](.*?)\[\/ruby\]/, "<ruby>$2<rt>$1</rt></ruby>"],
  [/(\/\*.*?\*\/)/, ""],
  [/\/\/\/.*/, ""],
  [/\[s\](.*?)\[\/s\]/, "<s>$1</s>"],
  [/\[size=(.*?)\](.*?)\[\/size\]/, '<span style="font-size:$1em">$2</span>'],
  [
    /\[ASIN\](.*?)\[\/ASIN\]/,
    '<a class="asin" title="$1" href="https://www.google.com/search?q=$1" target="_blank">🔗<span class="underline">ASIN</span></a>',
  ],
  [
    /\[ISBN\](.*?)\[\/ISBN\]/,
    '<a class="isbn" title="$1" href="https://www.google.com/search?q=$1" target="_blank">🔗<span class="underline">ISBN</span></a>',
  ],
  [
    /\[ASIN=(.*?)\](.*?)\[\/ASIN\]/,
    '<a class="asin" href="https://www.google.com/search?q=$1" target="_blank">$2</a>',
  ],
  [
    /\[mask\](.*?)\[\/mask\]/,
    '<span class="mask" title="你知道的太多了">$1</span>',
  ],
  [/\[tag\](.*?)\[\/tag\]/, '<span class="tag">$1</span>'],
  [/^#left:(.*)/, "<p class='aligned' style='text-align:left'>$1</p>"],
  [/^#center:(.*)/, "<p class='aligned' style='text-align:center'>$1</p>"],
  [/^#right:(.*)/, "<p class='aligned' style='text-align:right'>$1</p>"],
  [/^#quote:(.*)/, "<div class='quote aligned'>$1</div>"],
  [/^#mode:(.*)/, "<p><!--skip--></p>"],
  [/\[link=(.*?)\](.*?)\[\/link\]/, '<a href="$1" target="_blank">$2</a>'],
  [/\[link\](.*?)\[\/link\]/, '<a href="$1" target="_blank">$1</a>'],
  [/\[url=(.*?)\](.*?)\[\/url\]/, '<a href="$1" target="_blank">$2</a>'],
  [/\[url\](.*?)\[\/url\]/, '<a href="$1" target="_blank">$1</a>'],
  [/^\+ (.*)/, '<p class="list_item">$1</p>'],
  [/`(.+?)`/, '<span class="inline-code">$1</span>'],
];
const atxtRegexList_HeadingSubset = [
  [/\[color=(.*?)\](.*?)\[\/color\]/, '<span style="color:$1">$2</span>'],
  [/\[ruby=(.*?)\](.*?)\[\/ruby\]/, "<ruby>$2<rt>$1</rt></ruby>"],
  [/\[s\](.*?)\[\/s\]/, "<s>$1</s>"],
  [/\[tag\](.*?)\[\/tag\]/, '<span class="tag">$1</span>'],
  [/\[link=(.*?)\](.*?)\[\/link\]/, "<span>$2</span>"],
  [/\[link\](.*?)\[\/link\]/, "<span>$1</span>"],
  [/\[url=(.*?)\](.*?)\[\/url\]/, "<span>$2</span>"],
  [/\[url\](.*?)\[\/url\]/, "<span>$1</span>"],
];

function RenderContent(lines, filename) {
  let r = "";
  let encodeState = "";
  let tableHeaderDone = false;
  let count = 0;
  let leveledBlockStack = [];
  const toc = {
    text: "文章",
    html: "文章",
    children: [],
    level: 0,
    parent: null,
    selector: "article",
  };
  let currentTocParent = toc;
  for (const line of lines) {
    count++;
    let rendered = line.replace("\r", "");

    // START OF encodeState process
    if (encodeState == "code") {
      if (rendered == "[/code]") {
        encodeState = "";
        r += "</code></pre>";
        continue;
      }
      r += ReplaceEntity(rendered) + "\n";
      continue;
    }
    if (encodeState == "TSV" || encodeState == "CSV") {
      if (rendered == "[/" + encodeState + "]") {
        r += "</tbody></table>";
        encodeState = "";
        tableHeaderDone = false;
        continue;
      }
      const cells = SplitTableRow(rendered, encodeState);
      if (!tableHeaderDone) {
        r += "<table><thead><tr>";
        for (const cell of cells) {
          r += "<th>" + RenderTableCell(cell) + "</th>";
        }
        r += "</tr></thead><tbody>";
        tableHeaderDone = true;
      } else {
        r += "<tr>";
        for (const cell of cells) {
          r += "<td>" + RenderTableCell(cell) + "</td>";
        }
        r += "</tr>";
      }
      continue;
    }
    //   END OF encodeState process

    // START OF encodeState start tags
    let codeStartTagMatch = /\[code=(.*?)\]/.exec(rendered);
    if (rendered == "[code]" || codeStartTagMatch) {
      encodeState = "code";
      if (codeStartTagMatch) {
        r += rendered.replace(/\[code=(.*?)\]/, "<pre><code class='lang-$1'>");
      } else {
        r += "<pre><code class='hljs nohighlight'>";
      }
      continue;
    }
    let codeStateChanged = false;
    switch (rendered) {
      case "[TSV]":
      case "[CSV]":
        encodeState = rendered.substring(1, 4);
        tableHeaderDone = false;
        codeStateChanged = true;
        break;
    }
    if (codeStateChanged) {
      continue;
    }
    //   END OF encodeState start tags

    //[time]
    codeStartTagMatch = /\[time\](.*?)\[\/time\]/.exec(rendered);
    if (codeStartTagMatch) {
      let time = TryGetDate(codeStartTagMatch[1]);
      rendered = rendered.replace(
        codeStartTagMatch[0],
        "<p class='time' >" + sharedDatetimeFormat.format(time) + "</p>",
      );
    }

    let titleTest = RenderContentLine(rendered, [atxtTitleRegex]);
    if (titleTest.matches.length > 0) {
      rendered = titleTest.result;
      const heading_text = titleTest.matches[0][1];
      toc.html = RenderContentLine(
        heading_text,
        atxtRegexList_HeadingSubset,
      ).result;
      toc.text = heading_text;
    }

    let leveledBlockTest = RenderContentLine(rendered, [atxtLeveledBlockRegex]);
    rendered = leveledBlockTest.result;
    if (leveledBlockTest.matches.length > 0) {
      const level = parseInt(leveledBlockTest.matches[0][1]);
      const heading_text = leveledBlockTest.matches[0][2];
      const entry = {
        level: level,
        text: heading_text,
        html: RenderContentLine(heading_text, atxtRegexList_HeadingSubset)
          .result,
        children: [],
      };
      while (leveledBlockStack.length > 0) {
        const lastlevel = leveledBlockStack[leveledBlockStack.length - 1];
        if (lastlevel > level) {
          leveledBlockStack.pop();
          rendered = "</div>\n" + rendered;
          currentTocParent = currentTocParent.parent;
        } else if (lastlevel == level) {
          leveledBlockStack.pop();
          rendered = "</div>\n" + rendered;
          break;
        } else if (lastlevel < level) {
          currentTocParent =
            currentTocParent.children[currentTocParent.children.length - 1];
          break;
        }
      }
      currentTocParent.children.push(entry);
      entry.parent = currentTocParent;
      entry.id = `heading-${filename}-${count}`;
      entry.selector = "#" + entry.id;
      leveledBlockStack.push(level);

      if (needDrawOut(heading_text)) {
        rendered = rendered.replace(/(<h[1-6])/, "$1 class='drawout-h'");
      }

      rendered = rendered.replace(/(<h[1-6])/, `$1 id='${entry.id}'`);
    }

    rendered = RenderContentLine(rendered, atxtBlockRegexList).result;
    rendered = RenderContentLine(rendered, atxtBlockEndRegexList).result;
    rendered = RenderContentLine(rendered, atxtRegexList).result;

    // 类MD的图片&视频
    {
      let match;
      do {
        match = /\!((\[.*?\])+)\((.*?)\)/.exec(rendered);
        if (!match) break;
        let path = match[3];
        let classNames = "";
        let w, h;
        let param = match[1].substring(1, match[1].length - 1).split("][");
        let tag = "img";
        const video_option_kw = ["loop", "controls", "autoplay"];
        let v_options = [];
        for (const p of param) {
          if (p[0] <= "9" && p[0] >= "0") {
            if (!w) w = p;
            else if (!h) h = p;
          } else {
            if (p == "v") {
              tag = "video";
              continue;
            }
            if (tag == "video" && video_option_kw.includes(p)) {
              v_options.push(p);
              continue;
            }
            classNames += " " + p;
          }
        }
        let html;
        let sizeStyle = `${w ? "width:" + w + ";" : ""}${
          h ? "height:" + h + ";" : ""
        }`;
        if (tag == "video") {
          html = ` <video class='aimg${classNames}'
            style='${sizeStyle}'
            ${v_options.join(" ")} preload
            src='${imageRoot + path}' 
            onclick='this.paused?this.play():this.pause()'></video>`;
        } else {
          html = `<img class='aimg${classNames}' style='${sizeStyle}' src='${
            imageRoot + path
          }'>`;
        }
        rendered = rendered.replace(match[0], html);
      } while (match);
    }

    //empty line
    if (rendered == "") rendered = "<br>";

    if (
      //if should add <p></p>
      !((str) => {
        const reg_startswith = [
          /^<div/,
          /^<\/div/,
          /<^\/code>/,
          /^<p /,
          /^<h[1-6]/,
        ];
        for (let i = 0; i < reg_startswith.length; i++) {
          if (str.match(reg_startswith[i])) {
            return true;
          }
        }
        return false;
      })(rendered)
    ) {
      //should add <p></p>
      let pClass = "";
      if (needDrawOut(rendered)) {
        pClass += " drawout";
      }
      rendered =
        "<p id='line" + count + "' class='" + pClass + "'>" + rendered + "</p>";
    }

    r += rendered + "\n";
  }
  const text = r;
  // console.log(toc)
  return { text, toc };
}

function SplitTableRow(line, type) {
  const delimiter = type == "CSV" ? "," : "\t";
  const cells = [];
  let current = "";
  let inQuote = false;
  for (let i = 0; i < line.length; i++) {
    const ch = line[i];
    if (type == "CSV" && ch == '"') {
      if (inQuote && line[i + 1] == '"') {
        current += '"';
        i++;
      } else {
        inQuote = !inQuote;
      }
    } else if (ch == delimiter && !inQuote) {
      cells.push(current);
      current = "";
    } else {
      current += ch;
    }
  }
  cells.push(current);
  return cells;
}

function RenderTableCell(cell) {
  return RenderContentLine(cell.trim(), atxtRegexList).result;
}

// 保存每个表格的原始行顺序，用于恢复到“非激活”状态
const tableOriginalRows = new WeakMap();

function AttachTableSort(table) {
  const headerCells = table.querySelectorAll("thead th");
  if (headerCells.length === 0) return;

  const tbody = table.querySelector("tbody");
  if (!tbody) return;

  const originalRows = Array.from(tbody.children);
  tableOriginalRows.set(table, originalRows);

  headerCells.forEach((th, index) => {
    th.dataset.sort = "";
    th.onclick = () => SortByColumn(table, th, index);
  });
}

function SortByColumn(table, th, index) {
  const next =
    th.dataset.sort === "asc" ? "desc" : th.dataset.sort === "desc" ? "" : "asc";

  const headerCells = table.querySelectorAll("thead th");
  headerCells.forEach((cell) => (cell.dataset.sort = ""));

  const tbody = table.querySelector("tbody");

  if (next === "") {
    // 恢复原始顺序
    const originalRows = tableOriginalRows.get(table);
    if (originalRows) {
      tbody.innerHTML = "";
      for (const row of originalRows) tbody.appendChild(row);
    }
    return;
  }

  th.dataset.sort = next;

  const rows = Array.from(tbody.children);
  const values = rows.map((row) => {
    const cell = row.children[index];
    return cell ? cell.textContent.trim() : "";
  });

  const numeric = IsNumericColumn(values);

  // 为稳定排序记录原始位置
  const indexed = rows.map((row, i) => ({ row, value: values[i], i }));

  indexed.sort((a, b) => {
    const cmp = CompareValues(a.value, b.value, numeric);
    if (cmp !== 0) return next === "asc" ? cmp : -cmp;
    return a.i - b.i;
  });

  for (const item of indexed) tbody.appendChild(item.row);
}

function IsNumericColumn(values) {
  let hasValue = false;
  for (const v of values) {
    if (v === "") continue;
    hasValue = true;
    if (isNaN(Number(v))) return false;
  }
  return hasValue;
}

function CompareValues(a, b, numeric) {
  if (a === "" && b === "") return 0;
  if (a === "") return 1; // 空值始终排在末尾
  if (b === "") return -1;
  if (numeric) {
    return Number(a) - Number(b);
  }
  return a.localeCompare(b);
}

function RenderContentLine(line, reg) {
  let r = line;
  let matched = true;
  let matches = [];
  while (matched) {
    matched = false;
    for (let i = 0; i < reg.length; i++) {
      let match = reg[i][0].exec(r);
      if (!match) continue;
      r = r.replace(reg[i][0], reg[i][1]);
      matched = true;
      matches.push(match);
      break;
    }
  }
  return { result: r, matches: matches };
}
function ReplaceEntity(c) {
  return c.replaceAll("<", "&lt;").replaceAll(">", "&gt;");
}

function needDrawOut(content) {
  const list = ["「", "『", "（", "【"];
  for (const k of list) {
    if (content[0] == k) return true;
  }
  return false;
}
</script>
<style src="./article.css"></style>
<style src="../lib/highlightjs.css"></style>
<style scoped>
*[data-display="false"] {
  display: none;
}

input[type="text"] {
  font-size: 16px;
  height: 1em;
}

.filename_input {
  width: 7.5em;
}

.hide_link[data-exist="false"] {
  text-decoration: line-through;
  color: red;
}

.index_info,
.info_container {
  line-height: 1.5;
  margin-top: 0;
  margin-bottom: 0.2em;
  padding: 0;
}

table {
  border: none;
  border-spacing: 0;
}

td {
  vertical-align: super;
}

tr > td:nth-child(1) {
  white-space: nowrap;
}
</style>
