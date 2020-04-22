Installation af Ubuntu ROS i VMWare.

Hardware acceleration fungerer i VMware, og sikrer derfor noget højere fps.
# 1.
På AUs onthehub (https://aarhus.onthehub.com/) kan man finde download til VMWare. I søgefeltet tastes "vm", herefter kommer alle VMWare udgaver frem. Vi valgte at bruge VMWare Workstation 15.x Pro.

![](https://i.imgur.com/1XPaASb.png)

OBS: Under installationen af VMWare skal computeren genstartes flere gange.

# 2.
Når installationen er udført vælges "Open a Virtual Machine", herefter vælges: "Ubuntu1604ROS". Denne kan findes under lektion/modul 8 i bunden.

![](https://i.imgur.com/DCrFRsg.png)

Dette tager også lidt tid.

# 3.
Det er nu muligt at lave hardware acceleration for at forbedre fps i maskinen. Her vælges "Edit virtual machine settings" til højre, når Ubuntu maskinen er markeret.
![](https://i.imgur.com/AFBMQp0.png)

Under "Memory" er det muligt at forhøje mængden af RAM maskinen kan bruge.
Under "Processors" er det muligt at forhøje processorkraften.
Under "Display" vælges "Accelerate 3D Graphics". Herefter kan man øge mængden af grafisk hukommelse maskinen kan udnytte.

DET ER DOG VIGTIGT, AT MAN IKKE ALLOKERER FOR MEGET, DA DEN VIRTUELLE MASKINE IKKE KAN STARTE ELLERS. (Man får en fejlmeddelelse, hvis man har allokeret for meget)

# 4.
Hvis din maskine lukker Gazebo, skal man køre kommandoen "echo "export SVGA_VGPU10=0" >> ~/.profile" i terminalen og herefter genstarte sit system.

# 5.
???

# 6. 
Profit. 
![](https://i.imgur.com/XIhhpre.png)

Gazebo skulle meget gerne køre ordentligt.

