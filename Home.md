import pygame
import time
from pygame.locals import *
from daemon import *
pygame.init()
width_screen = 320
height_screen = 240
screen = pygame.display.set_mode((width_screen,height_screen))
pygame.font.init()
pygame.display.update()
#pygame.mouse.set_visible(False)
fontpath = pygame.font.match_font('SFNS display')
fontpath2 = pygame.font.match_font('SFNS display')

font = pygame.font.Font(fontpath,50)
fontSM = pygame.font.Font(fontpath,18)
fontsmall = pygame.font.Font(fontpath2,14)

fontTemperature = pygame.font.Font(fontpath,40)
fontHumidity = pygame.font.Font(fontpath,20)

fontMetro = pygame.font.Font(fontpath,14)


colourBlack = (64,64,64)
colourWhite = (255,255,255)

todayEvents = ["12:00 Dentiste","20:00 Diner Gugli"]
tomorrowEvents = ["21:00 La mouette de Tchekov"]

possibleModes = ["RATP","WEATHERFORECAST","WEATHER","AGENDA"]
possibleIcons = ["cloudy.png","rain.png","storm.png","sun.png","sun_cloud.png"]

class MyDaemon():
	def start(self):
		modeIndex = 0
		iconIndex = 0
		while True:
			#For tests
			mode = possibleModes[modeIndex]
			screen.fill(colourBlack)
			if (mode=="WEATHER"):
				icon = possibleIcons[iconIndex]
				
				#iconIndex = 1
				image = pygame.image.load(icon)
				
				width = image.get_width()
				height = image.get_height()
				logo = image.convert()
				screen.blit(logo,(width_screen/2-width/2,20))
				
				text_surface = font.render("25 C",True,colourWhite)
				screen.blit(text_surface,(120,20+width+10))
				text_surface = fontSM.render("temps mitige jusqu'a 16h",True,colourWhite)
				screen.blit(text_surface, (60,20+width+10+50))
			elif (mode=="WEATHERFORECAST"):
				icon = possibleIcons[iconIndex]
				
				#iconIndex = 1
				image = pygame.image.load(icon)
				
				width = image.get_width()
				height = image.get_height()
				logo = image.convert()
				screen.blit(logo,(width_screen/4-width/2,20))
				screen.blit(logo,(3*width_screen/4-width/2,20))
				
				
				temparature_Y  = 30+width
				
				text_surface = fontTemperature.render("25 C",True,colourWhite)
				text_width = text_surface.get_width()
				screen.blit(text_surface,(width_screen/4-text_width/2,temparature_Y))
				
				text_surface = fontTemperature.render("14 C",True,colourWhite)
				text_width = text_surface.get_width()
				screen.blit(text_surface,(3*width_screen/4-text_width/2,temparature_Y))
				
				text_height = text_surface.get_height()
				
				humidity_Y  = temparature_Y + text_height 
				
				text_surface = fontHumidity.render("10%",True,colourWhite)
				text_width = text_surface.get_width()
				screen.blit(text_surface,(width_screen/4-text_width/2,humidity_Y))
				
				text_surface = fontHumidity.render("100%",True,colourWhite)
				text_width = text_surface.get_width()
				screen.blit(text_surface,(3*width_screen/4-text_width/2,humidity_Y))
		
				
			elif(mode =="AGENDA"):
				icon="agenda.png"
				image = pygame.image.load(icon)
				
				width = image.get_width()
				height = image.get_height()
				logo = image.convert()
				y_position = height_screen/2 - height/2
				screen.blit(logo,(5,y_position))
				fontSM.set_underline(True)
				text_surface = fontSM.render("Aujourd'hui",True,colourWhite)
				screen.blit(text_surface,(width+20,30))
				
				start_line = 60
				i=0
				for e in todayEvents:
					text_surface = fontsmall.render(e,True,colourWhite)
					start_line = start_line+i*20
					screen.blit(text_surface,(width+20,start_line))
					i=i+1
				
				text_surface = fontSM.render("Demain",True,colourWhite)
				screen.blit(text_surface,(width+20,height_screen/2))
				start_line = height_screen/2+30
				i=0
				for e in todayEvents:
					text_surface = fontsmall.render(e,True,colourWhite)
					screen.blit(text_surface,(width+20,start_line+i*20))
					i=i+1
			
			elif(mode =="RATP"):
			
				iconOK = "ok.png"
				imageOK = pygame.image.load(iconOK).convert()
				iconKO = "nok.png"
				imageKO = pygame.image.load(iconKO).convert()
				
			
				icon = "metro_3.png"
				image = pygame.image.load(icon)
				logo = image.convert()	
				screen.blit(logo,(20,20))
				text = fontMetro.render("Metro 3",True,colourWhite)
				screen.blit(text,(80,25))
				screen.blit(imageOK,(260,20))
				
				icon = "rer_a.png"
				image = pygame.image.load(icon)
				logo = image.convert()	
				screen.blit(logo,(20,60))
				text = fontMetro.render("RER A",True,colourWhite)
				screen.blit(text,(80,65))
				screen.blit(imageKO,(260,60))
				
				icon = "metro_5.png"
				image = pygame.image.load(icon)
				logo = image.convert()	
				screen.blit(logo,(20,100))
				text = fontMetro.render("Metro 5",True,colourWhite)
				screen.blit(text,(80,105))
				screen.blit(imageKO,(260,100))
				
				icon = "metro_8.png"
				image = pygame.image.load(icon)
				logo = image.convert()	
				screen.blit(logo,(20,140))
				text = fontMetro.render("Metro 8",True,colourWhite)
				screen.blit(text,(80,145))
				screen.blit(imageOK,(260,140))
				
				icon = "metro_9.png"
				image = pygame.image.load(icon)
				logo = image.convert()	
				screen.blit(logo,(20,180))
				text = fontMetro.render("Metro 9",True,colourWhite)
				screen.blit(text,(80,185))
				screen.blit(imageOK,(260,180))
			
			for event in pygame.event.get():
				if (event.type is MOUSEBUTTONDOWN):
					modeIndex = (modeIndex+1) % len(possibleModes)
					iconIndex = (iconIndex+1) % len(possibleIcons)
			
			pygame.display.update()
			time.sleep(0.1)
			
if __name__ == "__main__":
	daemon = MyDaemon()
	daemon.start()