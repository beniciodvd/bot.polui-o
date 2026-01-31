import discord
from discord.ext import commands
import random
import os

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix='me fale.', intents=intents)

@bot.event
async def on_ready():
    print(f'Estamos logados como {bot.user}')



@bot.command()
async def hello(ctx):
    with open('images/download', 'rb') as imagem:
        file = discord.File(imagem)

    await ctx.send(f'Olá! eu sou um bot {bot.user}!', file=file)
bot.run('seu token')
