501:function punch(){P.fireT=.36;P.sw=.18;snd('punch');
517:  P.fireT-=dt;P.hitT-=dt;P.sw=Math.max(0,P.sw-dt);P.flash=Math.max(0,P.flash-dt);
533:function updPeds(dt){
577:function updBullets(dt){
593:function spawnMgr(dt){spT-=dt;if(spT>0)return;spT=1.2;G.thugT-=1.2;
612:function update(dt){
940:function mkHuman(look){
1149:  const pn=P.sw>0?Math.sin(P.sw/.18*Math.PI):0;
1204:  if(!P.car){setLook(PM,P.look.jacket,P.look.hair,P.look.skin,P.look.style,P.look.face,P.look.outfit);pose(PM,P.x,P.y,P.a,{mv:P.mv,walk:P.walk,sw:P.sw,gun:
1307:function drawPrev(){if(PR&&G.mode==='create'){PH.g.rotation.y=-1.2+Math.sin(performance.now()/1000)*.7;setLook(PH,P.look.jacket,P.look.hair,P.look.skin,P.l
1412:  else if(ENT.ph==='pick'){const L=ENT.lk;L.pos+=L.dir*L.sp*dt;if(L.pos>1){L.pos=1;L.dir=-1}if(L.pos<0){L.pos=0;L.dir=1}if(L.shake>0)L.shake-=dt;lkDraw();P
Shell cwd was reset to /home/