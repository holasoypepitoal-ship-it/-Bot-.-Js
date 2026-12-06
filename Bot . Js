// bot.js — Bot modular de WhatsApp en un solo archivo (Node.js)
// Dependencias: npm install whatsapp-web.js qrcode-terminal fluent-ffmpeg
// Requiere tener `ffmpeg` instalado en el sistema para el comando !voz.

const fs = require('fs');
const path = require('path');
const os = require('os');
const ffmpeg = require('fluent-ffmpeg');
const qrcode = require('qrcode-terminal');
const { Client, LocalAuth, MessageMedia } = require('whatsapp-web.js');

const client = new Client({
    authStrategy: new LocalAuth()
});

// Definición de comandos (puedes agregar más objetos aquí o extenderlos con Claude)
const commands = new Map();

function registerCommand(cmd) {
    commands.set(cmd.name.toLowerCase(), cmd);
}

registerCommand({
    name: 'ping',
    description: 'Verifica si el bot está activo',
    async execute({ msg }) {
        await msg.reply('🏓 ¡Pong! Bot en línea.');
    }
});

registerCommand({
    name: 'eco',
    description: 'Repite el texto que escribas (!eco hola)',
    async execute({ msg, args }) {
        const text = args.join(' ');
        if (!text) {
            await msg.reply('Escribe algo después de *!eco*. Ejemplo: `!eco hola`');
            return;
        }
        await msg.reply(text);
    }
});

registerCommand({
    name: 'sticker',
    description: 'Convierte una imagen o video corto en sticker',
    async execute({ msg }) {
        const target = msg.hasQuotedMsg ? await msg.getQuotedMessage() : msg;

        if (!target.hasMedia) {
            await msg.reply('Envía o responde a una *imagen o video corto* con *!sticker*.');
            return;
        }

        try {
            const media = await target.downloadMedia();
            await msg.reply(media, undefined, {
                sendMediaAsSticker: true,
                stickerName: 'MiBot',
                stickerAuthor: 'Comandos'
            });
        } catch (err) {
            console.error('Error en !sticker:', err);
            await msg.reply('❌ No pude crear el sticker con ese archivo.');
        }
    }
});

registerCommand({
    name: 'voz',
    description: 'Convierte un audio o video corto en nota de voz (.ogg)',
    async execute({ msg }) {
        const target = msg.hasQuotedMsg ? await msg.getQuotedMessage() : msg;

        if (!target.hasMedia) {
            await msg.reply('Responde a un *audio o video corto* con *!voz*.');
            return;
        }

        const tmpDir = os.tmpdir();
        const stamp = `${Date.now()}_${Math.random().toString(36).slice(2, 7)}`;
        const inputPath = path.join(tmpDir, `in_${stamp}`);
        const outputPath = path.join(tmpDir, `out_${stamp}.ogg`);

        try {
            const media = await target.downloadMedia();
            fs.writeFileSync(inputPath, Buffer.from(media.data, 'base64'));

            await new Promise((resolve, reject) => {
                ffmpeg(inputPath)
                    .noVideo()
                    .audioCodec('libopus')
                    .format('ogg')
                    .on('end', resolve)
                    .on('error', reject)
                    .save(outputPath);
            });

            if (!fs.existsSync(outputPath)) {
                throw new Error('No se generó el archivo de salida');
            }

            const outMedia = MessageMedia.fromFilePath(outputPath);
            await msg.reply(outMedia, undefined, { sendAudioAsVoice: true });
        } catch (err) {
            console.error('Error en !voz:', err);
            await msg.reply('❌ No pude convertir el audio (revisa que `ffmpeg` esté instalado).');
        } finally {
            if (fs.existsSync(inputPath)) fs.unlinkSync(inputPath);
            if (fs.existsSync(outputPath)) fs.unlinkSync(outputPath);
        }
    }
});

registerCommand({
    name: 'ayuda',
    description: 'Muestra la lista de comandos disponibles',
    async execute({ msg }) {
        const lines = Array.from(commands.values()).map(
            (c) => `• *!${c.name}* — ${c.description}`
        );
        await msg.reply(`🤖 *Comandos disponibles:*\n${lines.join('\n')}`);
    }
});

client.on('qr', (qr) => {
    console.log('\nEscanea este código QR con WhatsApp (Dispositivos vinculados > Vincular un dispositivo):\n');
    qrcode.generate(qr, { small: true });
});

client.on('ready', () => {
    console.log('✅ Bot de WhatsApp conectado y listo.');
});

client.on('message', async (msg) => {
    const body = (msg.body || '').trim();
    if (!body.startsWith('!')) return;

    const [rawName, ...args] = body.slice(1).split(/\s+/);
    const cmd = commands.get((rawName || '').toLowerCase());
    if (!cmd) return;

    try {
        await cmd.execute({ client, msg, args, commands });
    } catch (err) {
        console.error(`Error ejecutando !${cmd.name}:`, err);
        await msg.reply('❌ Ocurrió un error al ejecutar el comando.');
    }
});

client.initialize(); 
