#The concept 
Due to the hierarchical nature of computers, we will describe the system structure with a top-down approach. Let's start with the top view level and then decomposing it into its subparts. 
***
_N.B.: For a good understanding of this discussion we assume the knowledge (though qualitative) of the Von Neumann machine structural components._
***
The simplest possible depiction of Cheetah181 is the following.
<a href='http://postimage.org/' target='_blank'><img src='http://s33.postimg.org/mmi6s1gcf/Cheetah_disegno1s.png' border='0' alt="Cheetah disegno1s" /></a><br /><a target='_blank' href='http://postimage.org/index.php?lang=italian'></a><br /><br />On the right side the physical parts are hard wired to the Galileo board, which virtualizes all the elements on the left. So while the physical components communicate by wire, virtual components communicate through the code. To make possible the connection between the real and virtual worlds, the Galileo works like an interface: it translates the electrical signals from the physical components directly to code able to manipulate the data structures that simulate the virtual elements; vice versa the information contained into the data structures are transformed into electrical impulses to interact with the real world.

We wish to clarify that the Galileo board is not part of the structure in the strict sense of the term, but it's essential to make possible the hybrid nature of Cheetah181, halfway between the concrete and the abstract.