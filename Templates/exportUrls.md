
<%*
// ======================================================
// Obsidian Read It Later - V4
// 增量导出、并发读取、缓存、进度日志、安全更新
// ======================================================

const CONFIG = {
    maxChars: 1000,
    concurrency: 8,
    progressInterval: 100,
    cacheVersion: 4,
    forceFullScan: false,

    outputFolder: "utils/obsidian-urls",
    outputFile: "utils/obsidian-urls/notes-with-excerpt.json",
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
    new Notice("V4 正在运行，请勿重复执行。");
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
    const parts = path.split("/");
    let current = "";

    for (const part of parts) {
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

    console.log("[Read It Later V4]", text);
}

function elapsed() {
    return ((Date.now() - startTime) / 1000)
        .toFixed(2);
}

function extractExcerpt(text, maxChars) {
    const paragraphs = text
        .split(/\r?\n\s*\r?\n/)
        .map(p => p.trim())
        .filter(Boolean);

    return paragraphs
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

// ======================================================
// 3. 读取并提取单篇笔记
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

    // 没有 URL 的普通笔记也会建立缓存，
    // 避免每次启动时重复读取。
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
// 4. 加载本地增量缓存
// ======================================================

async function loadCache() {
    if (CONFIG.forceFullScan) {
        await appendLog("- 已启用强制全量扫描");
        return {};
    }

    try {
        if (!(await adapter.exists(CONFIG.cacheFile))) {
            await appendLog(
                "- 未发现缓存，本次建立完整缓存"
            );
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
            await appendLog(
                "- 缓存配置已变化，重新建立缓存"
            );
            return {};
        }

        await appendLog(
            `- 已加载缓存: ${Object.keys(data.files).length} 篇`
        );

        return data.files;

    } catch (error) {
        await appendLog(
            `- 缓存读取失败，将重新建立: ${error.message}`
        );

        return {};
    }
}

// ======================================================
// 5. 判断笔记是否发生变化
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

    logFile = await app.vault.create(
        logFilePath,
        ""
    );

    await appendLog("# Read It Later V4 导出日志");
    await appendLog(`- 开始时间: ${now.toLocaleString()}`);

    progressNotice = new Notice(
        "V4：正在检查笔记变化……",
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

    let reused = 0;
    let added = 0;
    let modified = 0;
    let deleted = 0;
    let processed = 0;
    let failed = 0;

    const errors = [];

    await appendLog(
        `- Markdown 文件总数: ${allFiles.length}`
    );

    await appendLog(
        `- 实际参与扫描: ${files.length}`
    );

    // --------------------------------------------------
    // 6.1 检查删除的笔记
    // --------------------------------------------------

    for (const path of Object.keys(oldCache)) {
        if (!currentPaths.has(path)) {
            deleted++;
        }
    }

    // --------------------------------------------------
    // 6.2 分类：复用缓存 / 需要重新读取
    // --------------------------------------------------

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

    // --------------------------------------------------
    // 6.3 分批并发读取变化的笔记
    // --------------------------------------------------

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

                    // 避免读取期间笔记发生修改，
                    // 导致旧内容被标记成最新缓存。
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

                    // 保留旧记录，但不更新旧时间戳。
                    // 下次运行仍然会尝试重新读取。
                    if (oldCache[path]) {
                        newCache[path] = oldCache[path];
                    }
                }

                processed++;
            })
        );

        const percent = pending.length
            ? (
                processed / pending.length * 100
            ).toFixed(1)
            : "100.0";

        progressNotice.setMessage(
            `V4 增量导出\n` +
            `读取: ${processed}/${pending.length}\n` +
            `进度: ${percent}%\n` +
            `缓存复用: ${reused}\n` +
            `失败: ${failed}\n` +
            `耗时: ${elapsed()} 秒`
        );

        if (
            processed - lastLogged >=
                CONFIG.progressInterval ||
            processed === pending.length
        ) {
            await appendLog(
                `- 读取进度: ${processed}/${pending.length}` +
                ` (${percent}%)，耗时 ${elapsed()} 秒`
            );

            lastLogged = processed;
        }

        // 让出事件循环，减少界面卡顿。
        await new Promise(resolve =>
            setTimeout(resolve, 0)
        );
    }

    // --------------------------------------------------
    // 6.4 合并所有有效记录
    // --------------------------------------------------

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

    // 有读取失败时，不覆盖正式导出文件，
    // 防止不完整的数据同步至 GitHub。
    if (failed > 0) {
        throw new Error(
            `${failed} 篇笔记读取失败，保留原导出文件`
        );
    }

    // --------------------------------------------------
    // 6.5 生成 JSON
    // --------------------------------------------------

    const jsonText = JSON.stringify(
        noteEntries,
        null,
        2
    );

    const existingFile =
        app.vault.getAbstractFileByPath(
            CONFIG.outputFile
        );

    let outputChanged = true;

    if (existingFile) {
        const oldText = await app.vault.read(existingFile);

        if (oldText === jsonText) {
            outputChanged = false;

            await appendLog(
                "- 导出内容没有变化，跳过 JSON 写入"
            );
        } else {
            // 不再先删除旧文件。
            await app.vault.modify(
                existingFile,
                jsonText
            );

            await appendLog(
                `- 已更新: ${CONFIG.outputFile}`
            );
        }

    } else {
        await app.vault.create(
            CONFIG.outputFile,
            jsonText
        );

        await appendLog(
            `- 已创建: ${CONFIG.outputFile}`
        );
    }

    // --------------------------------------------------
    // 6.6 保存本地缓存
    // --------------------------------------------------

    const cacheData = {
        version: CONFIG.cacheVersion,
        maxChars: CONFIG.maxChars,
        updatedAt: new Date().toISOString(),
        files: newCache
    };

    if (
        pending.length > 0 ||
        deleted > 0 ||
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

    // --------------------------------------------------
    // 6.7 输出统计
    // --------------------------------------------------

    const stats = {
        read: 0,
        reading: 0,
        unread: 0
    };

    for (const entry of noteEntries) {
        stats[entry.status]++;
    }

    await appendLog("## 导出统计");
    await appendLog(`- 已读: ${stats.read}`);
    await appendLog(`- 阅读中: ${stats.reading}`);
    await appendLog(`- 未读: ${stats.unread}`);

    await appendLog(
        `- JSON 大小: ${
            (
                new TextEncoder().encode(jsonText).length /
                1024 / 1024
            ).toFixed(2)
        } MB`
    );

    await appendLog(
        `- JSON 是否更新: ${outputChanged ? "是" : "否"}`
    );

    await appendLog(`- 总耗时: ${elapsed()} 秒`);
    await appendLog("- 状态: 成功");

    progressNotice.hide();

    new Notice(
        `V4 导出成功\n` +
        `收藏条目: ${noteEntries.length}\n` +
        `缓存复用: ${reused}\n` +
        `重新读取: ${processed}\n` +
        `耗时: ${elapsed()} 秒`,
        8000
    );

// ======================================================
// 7. 全局异常处理
// ======================================================

} catch (error) {
    console.error("[Read It Later V4]", error);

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
        `V4 导出失败：${error.message}`,
        10000
    );

// ======================================================
// 8. 释放运行锁
// ======================================================

} finally {
    app[lockKey] = false;
}

%>
