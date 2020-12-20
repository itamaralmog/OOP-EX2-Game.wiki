# How to use in every class
   1. class NodeData
   2. class EdgeData
   3. class DWGraph_DS
   4. class DWGraph_Algo
   5. class Arena
   6. class CL_Agent

   7. class CL_Pokemon

   8. class Login

   9. class MyFrame1

   10. class myPanel

   11. class Point3D 

   12. class Range

   13. class Range2D

   14. class Range2Range

## class NodeData
Create an object:
```
node_data n1=new NodeData();
node_data n2=new NodeData(0,0,0,"");
NodeData.Geo p1 = new NodeData.Geo();
NodeData.Geo p2 = new NodeData.Geo(0,0,0);
```
Using functions:
```
int key=n.getKey;
boolean equal =n1.equals(n2);
double dis = p1.distance(p2); 
```
## class EdgeData
Create an object:
```
node_data n1=new NodeData();
node_data n2=new NodeData(0,0,0,"");
EdgeData e1=new EdgeData(n1,n2,0);
EdgeData e2=new EdgeData(n1,n2,0,0,"");
```
Using functions:
```
boolean equal =e1.equals(e2); 
```
## class DWGraph_DS
Create an object:
```
node_data n1=new NodeData();
node_data n2=new NodeData(0,0,0,"");
DWGraph_DS g1=new DWGraph_DS();
DWGraph_DS g2=new DWGraph_DS();
```
Using functions:
```
g1.addNode(n1);
g1.addNode(n2)
g1.connect(n1.getKey,n2.getKey,0);
boolean equal =g1.equals(g2); 
```
## class DWGraph_Algo
Create an object:
```
node_data n1=new NodeData();
node_data n2=new NodeData(0,0,0,"");
DWGraph_DS g1=new DWGraph_DS();
DWGraph_DS g2=new DWGraph_DS();
DWGraph_Algo algo = new DWGraph_Algo();

```
Using functions:
```
g1.addNode(n1);
g1.addNode(n2)
g1.connect(n1.getKey,n2.getKey,0);
algo.init(g1);
algo.isConnected();
```
## class Arena
Create an object:
```
game_service game = Game_Server_Ex2.getServer(scenario_num); 
String g = game.getGraph();
Arena ar1=new Arena();

Arena ar2=new Arena();
```
Using functions:
```
ar1.setGraph(g);
ar1.getAgent(game.toString(),graph);
```
## class CL_Agent
Create an object:
```
node_data n1=new NodeData();
node_data n2=new NodeData(0,0,0,"");
game_service game = Game_Server_Ex2.getServer(scenario_num); 
String g = game.getGraph();
ar1.setGraph(g);
CL_Agent agentI = new CL_Agent(ar1.getGraph(),n1.getKey());
Arena ar1=new Arena();
Arena ar2=new Arena();
```
Using functions:
```
List<CL_Agent> a=ar1.getAgents(game.toString(),graph);
for(int i = 0 ; i< a.size();++i){
  CL_Agent ai= a.get(i);
}

```
## class CL_Pokemon
Create an object:
```
node_data n1=new NodeData();
node_data n2=new NodeData(0,0,0,"");
EdgeData e1=new EdgeData(n1,n2,0);
Point3D point=new Point3D();
CL_Pokemon p1=new CL_Pokemon(point,0,0,0,e1);
game_service game = Game_Server_Ex2.getServer(scenario_num); 
String g = game.getGraph();
ar1.setGraph(g);
Arena ar1=new Arena();
Arena ar2=new Arena();
```
Using functions:
```
List<CL_Pokemon> p=ar1.json2Pokemons(game.getPokemons());
for(int i = 0 ; i< p.size();++i){
  CL_Pokemon pi= p.get(i);
}

```
## class Login
Create an object:
```
Login l = new Login(1000,700,sharedLevelBuffer,loginData);
```
## class MyFrame1
Create an object:
```
game_service game = Game_Server_Ex2.getServer(scenario_num); 
MyFrame1 f = new MyFrame1("test Ex2",game);
```
## class myPanel
Create an object:
```
game_service game = Game_Server_Ex2.getServer(scenario_num); 
myPanel f = new myPanel(game);
```
## class Point3D 
Create an object:
```
Point3D  p1 = new Point3D (1,1,1);
Point3D  p2 = new Point3D (0,0,0);
```
Using functions:
```
boolean equal =p1.equals(p2);
double dis = p1.distance(p2); 
```
## class Range
Create an object:
```
Range  r1 = new Range(1,1);
Range  r2 = new Range(0,0);
```
Using functions:
```
boolean isIn =r1.isIn(1);
double p = r2.getPortion(3); 
```
## class Range2D
Create an object:
```
geo_location g = new NodeData.Geo();
Range  r1 = new Range(1,1);
Range  r2 = new Range(0,0);
Range2D towD=new Range2D(r1,r2)
```
Using functions:
```
Point3D p = towD.getPortion(g); 
```
## class Range2Range
Create an object:
```
geo_location g = new NodeData.Geo();
Range  r1 = new Range(1,1);
Range  r2 = new Range(0,0);
Range2D towD1=new Range2D(r1,r2)
Range2D towD2=new Range2D(r1,r2)
Range2Range r2r=new Range2Range(towD1,towD2);
```
Using functions:
```
 geo_location g2=r2r.world2frame(g);
```