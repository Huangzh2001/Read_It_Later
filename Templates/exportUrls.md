<%*
// Obsidian Read It Later V4.1
// 增量导出 + 完整摘要 + 轻量索引 + 版本清单

const CONFIG = {
    maxChars: 1000,
    concurrency: 8,
    progressInterval: 100,
    cacheVersion: 4,
    forceFullScan: false,

    outputFolder: "utils/obsidian-urls",
    outputFile: "utils/obsidian-urls/notes-with-excerpt.json",
    indexFile: "utils/obsidian-urls/notes-index.json",
    manifestFile: "utils/obsidian-urls/manifest.json",
    logFolder: "utils/obsidian-urls/logs",

    cacheFile: `${app.vault.configDir}/read-it-later-cache-v4.json`,

    excludedFolders: [
        "utils/obsidian-urls/"
    ]
};

// ======================================================
// 1. 防止重复执行
// ======================================================

const lockKey = "__readItLaterV4Running";

if (app[lockKey]) {
    new Notice("V4.1 正在运行，请勿重复执行。");
    return;
}

app[lockKey] = true;

const startTime = Date.now();
const adapter = app.vault.adapter;
const now = new Date();

const pad = n => String(n).padStart(2, "0");

const timestamp =
    `${now.getFullYear()}-` +
    `${pad(now.getMonth() + 1)}-` +
    `${pad(now.getDate())}_` +
    `${pad(now.getHours())}-` +
    `${pad(now.getMinutes())}-` +
    `${pad(now.getSeconds())}-` +
    `${now.getMilliseconds()}`;

const logFilePath =
    `${CONFIG.logFolder}/${timestamp}.md`;

let logFile = null;
let logLines = [];
let progressNotice = null;

// ======================================================
// 2. 辅助函数
// ======================================================

async function ensureFolder(path) {
    let current = "";

    for (const part of path.split("/")) {
        current = current
            ? `${current}/${part}`
            : part;

        if (!app.vault.getAbstractFileByPath(current)) {
            await app.vault.createFolder(current);
        }
    }
}

async function appendLog(text) {
    logLines.push(text);

    if (logFile) {
        await app.vault.modify(
            logFile,
            logLines.join("\n") + "\n"
        );
    }

    console.log("[Read It Later V4.1]", text);
}

function elapsed() {
    return ((Date.now() - startTime) / 1000)
        .toFixed(2);
}

function byteSize(text) {
    return new TextEncoder().encode(text).length;
}

function formatSize(bytes) {
    return (bytes / 1024 / 1024).toFixed(2) + " MiB";
}

function extractExcerpt(text, maxChars) {
    return text
        .split(/\r?\n\s*\r?\n/)
        .map(p => p.trim())
        .filter(Boolean)
        .join("\n\n")
        .slice(0, maxChars);
}

function cleanValue(value) {
    return String(value ?? "")
        .trim()
        .replace(/^(['"])([\s\S]*)\1$/, "$2")
        .trim();
}

function normalizeStatus(value) {
    const status = cleanValue(value).toLowerCase();

    if (status === "readed" || status === "read") {
        return "read";
    }

    if (status === "reading") {
        return "reading";
    }

    return "unread";
}

function isExcluded(file) {
    return CONFIG.excludedFolders.some(
        folder => file.path.startsWith(folder)
    );
}

async function readOutput(path) {
    if (!(await adapter.exists(path))) {
        return null;
    }

    return await adapter.read(path);
}

async function writeOutput(path, text) {
    const oldText = await readOutput(path);

    if (oldText === text) {
        await appendLog(`- 内容无变化: ${path}`);
        return false;
    }

    const file = app.vault.getAbstractFileByPath(path);

    if (file) {
        await app.vault.modify(file, text);
    } else {
        await app.vault.create(path, text);
    }

    await appendLog(`- 已更新: ${path}`);

    return true;
}

async function sha256(text) {
    const bytes = new TextEncoder().encode(text);

    const digest = await globalThis.crypto.subtle.digest(
        "SHA-256",
        bytes
    );

    return Array.from(
        new Uint8Array(digest),
        b => b.toString(16).padStart(2, "0")
    ).join("");
}

// ======================================================
// 3. 读取单篇笔记
// ======================================================

async function parseNote(file) {
    const content = await app.vault.read(file);

    const frontmatter =
        app.metadataCache.getFileCache(file)?.frontmatter;

    const urlMatch =
        content.match(/^url:[ \t]*(.+)$/m);

    const statusMatch =
        content.match(/^status:[ \t]*(.+)$/m);

    const url = cleanValue(
        typeof frontmatter?.url === "string"
            ? frontmatter.url
            : urlMatch?.[1]
    );

    if (!url) {
        return null;
    }

    const status = normalizeStatus(
        frontmatter?.status ?? statusMatch?.[1]
    );

    let body = content
        .replace(
            /^\uFEFF?---[ \t]*\r?\n[\s\S]*?\r?\n---[ \t]*(?:\r?\n|$)/,
            ""
        )
        .trim();

    body = body
        .split(/\r?\n/)
        .filter(line =>
            !/^(url|status|date|tags):\s*/i.test(line)
        )
        .join("\n")
        .trim();

    return {
        noteTitle: file.basename,
        url: url,
        excerpt: extractExcerpt(
            body,
            CONFIG.maxChars
        ),
        status: status
    };
}

// ======================================================
// 4. 加载原有 V4 增量缓存
// ======================================================

async function loadCache() {
    if (CONFIG.forceFullScan) {
        await appendLog("- 已启用强制全量扫描");
        return {};
    }

    try {
        if (!(await adapter.exists(CONFIG.cacheFile))) {
            await appendLog("- 未发现缓存，建立完整缓存");
            return {};
        }

        const raw = await adapter.read(CONFIG.cacheFile);
        const data = JSON.parse(raw);

        if (
            data.version !== CONFIG.cacheVersion ||
            data.maxChars !== CONFIG.maxChars ||
            !data.files ||
            typeof data.files !== "object" ||
            Array.isArray(data.files)
        ) {
            await appendLog("- 缓存配置变化，重新建立缓存");
            return {};
        }

        await appendLog(
            `- 已加载缓存: ${Object.keys(data.files).length} 篇`
        );

        return data.files;

    } catch (error) {
        await appendLog(
            `- 缓存读取失败: ${error.message}`
        );

        return {};
    }
}

// ======================================================
// 5. 判断笔记是否变化
// ======================================================

function isUnchanged(file, cached) {
    return Boolean(
        cached &&
        cached.mtime === file.stat.mtime &&
        cached.size === file.stat.size &&
        Object.prototype.hasOwnProperty.call(
            cached, "entry"
        ) &&
        (
            cached.entry === null ||
            (
                typeof cached.entry?.url === "string" &&
                typeof cached.entry?.noteTitle === "string" &&
                typeof cached.entry?.excerpt === "string" &&
                ["read", "reading", "unread"]
                    .includes(cached.entry?.status)
            )
        )
    );
}

// ======================================================
// 6. 主程序
// ======================================================

try {
    await ensureFolder(CONFIG.outputFolder);
    await ensureFolder(CONFIG.logFolder);

    logFile = await app.vault.create(logFilePath, "");

    await appendLog("# Read It Later V4.1 导出日志");

    await appendLog(
        `- 开始时间: ${now.toLocaleString()}`
    );

    progressNotice = new Notice(
        "V4.1：正在检查笔记变化……",
        0
    );

    const oldCache = await loadCache();
    const newCache = Object.create(null);

    const allFiles = app.vault.getMarkdownFiles();

    const files = allFiles
        .filter(file => !isExcluded(file))
        .sort((a, b) => a.path.localeCompare(b.path));

    const currentPaths = new Set(
        files.map(file => file.path)
    );

    const pending = [];
    const errors = [];

    let reused = 0;
    let added = 0;
    let modified = 0;
    let deleted = 0;
    let processed = 0;
    let failed = 0;

    await appendLog(
        `- Markdown 文件总数: ${allFiles.length}`
    );

    await appendLog(
        `- 实际参与扫描: ${files.length}`
    );

    // 检查已删除的笔记

    for (const path of Object.keys(oldCache)) {
        if (!currentPaths.has(path)) {
            deleted++;
        }
    }

    // 区分未变化与发生变化的笔记

    for (const file of files) {
        const cached = oldCache[file.path];

        if (isUnchanged(file, cached)) {
            newCache[file.path] = cached;
            reused++;
        } else {
            pending.push(file);

            if (cached) {
                modified++;
            } else {
                added++;
            }
        }
    }

    await appendLog(`- 缓存复用: ${reused}`);
    await appendLog(`- 新增笔记: ${added}`);
    await appendLog(`- 修改笔记: ${modified}`);
    await appendLog(`- 移除旧路径: ${deleted}`);
    await appendLog(`- 需要读取正文: ${pending.length}`);

    // ==================================================
    // 6.1 并发读取变化的笔记
    // ==================================================

    let lastLogged = 0;

    for (
        let i = 0;
        i < pending.length;
        i += CONFIG.concurrency
    ) {
        const batch = pending.slice(
            i,
            i + CONFIG.concurrency
        );

        await Promise.all(
            batch.map(async file => {
                const path = file.path;

                try {
                    const beforeMtime = file.stat.mtime;
                    const beforeSize = file.stat.size;

                    const entry = await parseNote(file);

                    if (
                        file.path !== path ||
                        file.stat.mtime !== beforeMtime ||
                        file.stat.size !== beforeSize
                    ) {
                        throw new Error(
                            "读取期间文件发生变化"
                        );
                    }

                    newCache[path] = {
                        mtime: beforeMtime,
                        size: beforeSize,
                        entry: entry
                    };

                } catch (error) {
                    failed++;

                    errors.push(
                        `${path}: ${error.message}`
                    );

                    if (oldCache[path]) {
                        newCache[path] = oldCache[path];
                    }
                }

                processed++;
            })
        );

        const percent = pending.length
            ? (processed / pending.length * 100).toFixed(1)
            : "100.0";

        progressNotice.setMessage(
            `V4.1 增量导出\n` +
            `读取: ${processed}/${pending.length}\n` +
            `进度: ${percent}%\n` +
            `缓存复用: ${reused}\n` +
            `失败: ${failed}\n` +
            `耗时: ${elapsed()} 秒`
        );

        if (
            processed - lastLogged >= CONFIG.progressInterval ||
            processed === pending.length
        ) {
            await appendLog(
                `- 读取进度: ${processed}/${pending.length}` +
                ` (${percent}%)，耗时 ${elapsed()} 秒`
            );

            lastLogged = processed;
        }

        await new Promise(resolve =>
            setTimeout(resolve, 0)
        );
    }

    // ==================================================
    // 6.2 合并有效记录
    // ==================================================

    const noteEntries = Object.keys(newCache)
        .sort((a, b) => a.localeCompare(b))
        .map(path => newCache[path].entry)
        .filter(entry => entry !== null);

    await appendLog(
        `- 有效收藏条目: ${noteEntries.length}`
    );

    await appendLog(
        `- 读取失败数量: ${failed}`
    );

    if (errors.length > 0) {
        await appendLog("## 异常文件");

        for (const error of errors) {
            await appendLog(`- ${error}`);
        }
    }

    if (failed > 0) {
        throw new Error(
            `${failed} 篇笔记读取失败，保留原导出文件`
        );
    }

    // ==================================================
    // 6.3 生成完整 JSON
    // ==================================================

    progressNotice.setMessage(
        "V4.1：正在生成完整数据和轻量索引……"
    );

    const fullJsonText = JSON.stringify(
        noteEntries,
        null,
        2
    );

    // ==================================================
    // 6.4 生成轻量索引
    // ==================================================

    const indexEntries = noteEntries.map(note => ({
        url: note.url,
        noteTitle: note.noteTitle,
        status: note.status
    }));

    // 不包含摘要，不使用缩进，进一步减小体积

    const indexText = JSON.stringify(indexEntries);

    const indexBytes = byteSize(indexText);

    // ==================================================
    // 6.5 生成版本清单
    // ==================================================

    const version = await sha256(indexText);

    let oldManifest = null;

    try {
        const oldManifestText =
            await readOutput(CONFIG.manifestFile);

        if (oldManifestText) {
            oldManifest = JSON.parse(oldManifestText);
        }
    } catch (error) {
        await appendLog("- 旧版本清单无效，将重新生成");
    }

    const updatedAt =
        oldManifest?.version === version &&
        oldManifest?.updatedAt
            ? oldManifest.updatedAt
            : new Date().toISOString();

    const manifest = {
        schema: 1,
        version: version,
        updatedAt: updatedAt,
        count: indexEntries.length,
        indexFile: "notes-index.json",
        bytes: indexBytes
    };

    const manifestText = JSON.stringify(
        manifest,
        null,
        2
    );

    // ==================================================
    // 6.6 写入三个正式文件
    // ==================================================

    const fullChanged = await writeOutput(
        CONFIG.outputFile,
        fullJsonText
    );

    const indexChanged = await writeOutput(
        CONFIG.indexFile,
        indexText
    );

    // 最后写入版本清单

    const manifestChanged = await writeOutput(
        CONFIG.manifestFile,
        manifestText
    );

    // ==================================================
    // 6.7 保存本地增量缓存
    // ==================================================

    const cacheData = {
        version: CONFIG.cacheVersion,
        maxChars: CONFIG.maxChars,
        updatedAt: new Date().toISOString(),
        files: newCache
    };

    if (
        pending.length > 0 ||
        deleted > 0 ||
        CONFIG.forceFullScan ||
        !(await adapter.exists(CONFIG.cacheFile))
    ) {
        await adapter.write(
            CONFIG.cacheFile,
            JSON.stringify(cacheData)
        );

        await appendLog("- 本地增量缓存已保存");

    } else {
        await appendLog("- 缓存无变化，跳过写入");
    }

    // ==================================================
    // 6.8 导出统计
    // ==================================================

    const stats = {
        read: 0,
        reading: 0,
        unread: 0
    };

    for (const entry of noteEntries) {
        stats[entry.status]++;
    }

    const fullBytes = byteSize(fullJsonText);

    const reduction = fullBytes
        ? (100 - indexBytes / fullBytes * 100).toFixed(2)
        : "0.00";

    await appendLog("## 阅读状态统计");

    await appendLog(`- 已读: ${stats.read}`);
    await appendLog(`- 阅读中: ${stats.reading}`);
    await appendLog(`- 未读: ${stats.unread}`);

    await appendLog("## 导出文件统计");

    await appendLog(
        `- 完整 JSON: ${formatSize(fullBytes)}`
    );

    await appendLog(
        `- 轻量索引: ${formatSize(indexBytes)}`
    );

    await appendLog(
        `- 版本清单: ${byteSize(manifestText)} 字节`
    );

    await appendLog(
        `- 索引体积减少: ${reduction}%`
    );

    await appendLog(
        `- 完整 JSON 更新: ${fullChanged ? "是" : "否"}`
    );

    await appendLog(
        `- 轻量索引更新: ${indexChanged ? "是" : "否"}`
    );

    await appendLog(
        `- 版本清单更新: ${manifestChanged ? "是" : "否"}`
    );

    await appendLog(`- 数据版本: ${version}`);
    await appendLog(`- 总耗时: ${elapsed()} 秒`);
    await appendLog("- 状态: 成功");

    progressNotice.hide();

    new Notice(
        `V4.1 导出成功\n` +
        `收藏条目: ${noteEntries.length}\n` +
        `缓存复用: ${reused}\n` +
        `重新读取: ${processed}\n` +
        `完整数据: ${formatSize(fullBytes)}\n` +
        `轻量索引: ${formatSize(indexBytes)}\n` +
        `索引体积减少: ${reduction}%\n` +
        `耗时: ${elapsed()} 秒`,
        10000
    );

// ======================================================
// 7. 异常处理
// ======================================================

} catch (error) {
    console.error("[Read It Later V4.1]", error);

    try {
        await appendLog(`- 出错: ${error.message}`);
        await appendLog(`- 总耗时: ${elapsed()} 秒`);
        await appendLog("- 状态: 失败");

    } catch (logError) {
        console.error("日志写入失败", logError);
    }

    if (progressNotice) {
        progressNotice.hide();
    }

    new Notice(
        `V4.1 导出失败：${error.message}`,
        10000
    );

} finally {
    app[lockKey] = false;
}

%>