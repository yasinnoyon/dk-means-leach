# dk-means-leach
None selected 

Skip to content
Using Gmail with screen readers
dk-means 

3 of 10
updated my main protocol dk-means leach_ied
Inbox

yasin WSNs <yasinwsns@gmail.com>
Attachments
Sun, Mar 29, 4:40 PM
to me, md._24004817


 4 Attachments
  •  Scanned by Gmail
support.sp@baseus.com. Press tab to insert.
InitialCentroid.cc
100%
//****************************************************************************
//*  Copyright (c) Federal University of Para, Brazil - 2011                 *
//*  Developed at the Research Group on Computer Network and Multimedia      *
//*  Communication (GERCOM)                                                  *
//****************************************************************************/

#include "InitialCentroid.h"


// 🔥 THIS LINE IS REQUIRED FOR OMNeT++ TO LOAD YOUR MODULE
Define_Module(initialCentroid);
// Utility function implementation
bool cmpRssi(const ICInfo& a, const ICInfo& b) {
    if (a.rssi != b.rssi) {
        return a.rssi > b.rssi;
    }
    return a.src < b.src;
}
bool cmpRssiCH(const CHInfo& a, const CHInfo& b)
{
    if (a.rssi != b.rssi)
        return a.rssi > b.rssi;   // stronger RSSI first
    return a.chId < b.chId;       // deterministic tie-break
}


// Helper function for set to string conversion
std::string initialCentroid::setToString(const std::set<int>& s) {
    std::stringstream ss;
    bool first = true;
    for (int id : s) {
        if (!first) ss << ",";
        ss << id;
        first = false;
    }
    return ss.str();
}

// Add this method anywhere in your InitialCentroid.cc file
double initialCentroid::calculateWeightedScore(double energy, double distance) {
    double maxEnergy = 200.0;      // Maximum energy in your simulation (Joules)
    double maxDistance = 50.0;     // Maximum distance in 70x70m network (meters)
    
    // Normalize to [0,1] range for fair comparison
    double normEnergy = std::min(1.0, energy / maxEnergy);
    double normDistance = std::max(0.0, 1.0 - (distance / maxDistance));
    
    // Weighted score: 70% energy + 30% distance to sink
    return (0.90* normEnergy) + (0.10* normDistance);
}

// 🔥 CRITICAL: Use initialize() instead of startup() for OMNeT++ repetitions
void initialCentroid::startup() {
    // Full state reset for every repetition

    K = par("K");
    roundLength = par("roundLength");
    slotLength = par("slotLength");
    advPacketSize = par("advPacketSize");
    joinPacketSize = par("joinPacketSize");
    tdmaPacketSize = par("tdmaPacketSize");
    dataPacketSize = par("dataPacketSize");
    applicationID = par("applicationID").stringValue();
    isSink = par("isSink");
    subkmeansIteration = 0;
    kmeansIteration = 0;
    globalIterationCount = 0;
    prevglobalIterationCount = 0;
    lastIteration = -1;
    //globalStabilityReached = false;
    clustersStable = false;
    g_iterEndSent = false;
    isFinalIC = false;
    isInitialCentroid = false;
    isNewInitialCentroid = false;
    isInKMeansPhase = false;
    unstable = false;
    unstableself = false;
    lastroundIC = false;
    lastRoundIC = false;
    hasAttemptedElection = false;
    finalCount = 0;
    stableCount = 0;
    alreadyGaveUp = false;
    endFormClus = false;
    numICHeard = 0;
    afterMaxVoteCount = 0;
    firstSetupDone = false;
    canActivate =false;
    isICNow =false;
    // Clear all containers
    members.clear();
    prevMemberIds.clear();
    finalMemberList.clear();
    ICcandidates.clear();
    iterationICs.clear();
    iterationICs.resize(1);
    iterationICs[0].resize(5);
    currentICsMembers.clear();
    stableVotedICs.clear();
    memberIds.clear();
    stableRounds.clear();
    currentICs.clear();
    selectedICs.clear();
    icArray.clear();
    readXMLparams();  // This reads power levels from XML
    icCounter = 0;
    globalInitialICReached = false;
    
    lastSentCounter = -1;
    finalSent = false;
    finalSentCount = 0;
    finalICSequence.clear();
    finalListenIndex = 0;
    isMyTurnToListen = false;
    isFinalICNode = false;
    isFirstFinalIC = false;
    myClusterCH = -1;
    electedCH = -1; 
    hasCH = false;
    myCH = CHInfo();
    joinScheduled =false;
    bool iHaveSlot = false;
chTermStartEnergy = 0.0;
chTermEnergyCaptured = false;

    // ✅ Set initial radio state and power
    setStateRx();     // Set radio to receive mode
    setPowerLevel(maxPower);   
    

    trace() << "🔄 RESET: globalStabilityReached = " << globalStabilityReached;
    // Initialize mobility
    mobility = check_and_cast<VirtualMobilityManager*>(
        getParentModule()->getParentModule()->getSubmodule("MobilityManager")
    );
    if (mobility) {
        myX = mobility->getLocation().x;
        myY = mobility->getLocation().y;
        trace() << "📍 Node " << self << " at (" << myX << ", " << myY << ")";
    } else {
        myX = myY = 0.0;
        trace() << "⚠️ Node " << self << " NO MOBILITY ACCESS";
    }
    
    // ✅ FIXED: Remove getSimulation() call (not available in OMNeT++ 3.3)
    trace() << "✅ FULL STATE RESET FOR NEW SIMULATION";
if (!isSink) {
   
    setTimer(START_ROUND,0);
    trace() << "📈 Node " << self << " scheduled START_ROUND at T=";
}
    // 🔥 ADD THIS INSIDE startup() method (since sink is at 35,35):
    /*if (self != 0) {
        // Sink is at (0,0), so distance = sqrt(x² + y²)
        double distanceToSink = sqrt(pow(myX - 35.0, 2) + pow(myY - 35.0, 2));
        
        // Get residual energy from ResourceManager
        ResourceManager* rm = getRM();
        if (rm) {
            double initE = rm->par("initialEnergy").doubleValue();
            double spentE = rm->getSpentEnergy();
            residualEnergy = std::max(0.0, initE - spentE);
        }
    }*/
    
    trace() << "✅ FULL STATE RESET FOR NEW SIMULATION";
}
//added by me
ResourceManager* initialCentroid::getRM() 
{
    cModule* comm = getParentModule();
    if (!comm) {
        trace() << "ERROR: Communication module not found for node " << self;
        return nullptr;
    }

    cModule* node = comm->getParentModule();
    if (!node) {
        //trace() << "ERROR: Node module not found for node " << self;
        return nullptr;
    }

    cModule* rmMod = node->getSubmodule("ResourceManager");
    if (!rmMod) {
        //trace() << "ERROR: ResourceManager submodule not found for node " << self;
        return nullptr;
    }

    return dynamic_cast<ResourceManager*>(rmMod);
}

void initialCentroid::fromApplicationLayer(cPacket *pkt, const char *destination)
{
    if (!isSink) {

    string dst(destination);
    InitialCentroidPacket *netPacket =
        new InitialCentroidPacket("IC data packet", NETWORK_LAYER_PACKET);

    netPacket->setInitialCentroidPacketKind(DATA_PACKET);
    netPacket->setByteLength(dataPacketSize);
    netPacket->setSource(SELF_NETWORK_ADDRESS);
    encapsulatePacket(netPacket, pkt);


    if (!isCurrentCH && globalStabilityReached && hasCH) {
        // Member with known CH → buffer for transmission
                // Member → CH
			//CHInfo info = *CHcandidates.begin();
			stringstream buffer;
			buffer << electedCH;
			string dst = buffer.str();
			netPacket->setDestination(dst.c_str());
			bufferPacket(netPacket);
        trace() << "🏷️  [MEMBER] To CH " << electedCH;
    }
    else if (!isCurrentCH && !globalStabilityReached) {
        // Setup phase → temporary buffer
        tempTXBuffer.push(netPacket);
        trace() << "⏳ [HOLD] No CH yet";
    }
    else if (isCurrentCH && globalStabilityReached) {
        // CH buffers for aggregation
        trace() << "🏷️  [CH] To sink | Agg buffer: " << bufferAggregate.size();
	bufferAggregate.push_back(*netPacket);
       
    }
        else {
        // SAFETY FALLBACK
        trace() << "⏳ [HOLD] No CH yet electedCH =  "<< electedCH;
        tempTXBuffer.push(netPacket);
    }
}
}

void initialCentroid::fromMacLayer(cPacket *pkt, int macAddress, double rssi, double lqi)
{
    if (InitialCentroidPacket *netPacket = dynamic_cast<InitialCentroidPacket*>(pkt)) {
        	if (!netPacket)
		return;
		
        switch (netPacket->getInitialCentroidPacketKind()) {

case DATA_PACKET: {

    string dst(netPacket->getDestination());
	if (isCurrentCH && dst.compare(SELF_NETWORK_ADDRESS) == 0){
				trace() << "Node " << self << " Aggregate Data Frame \n";
				bufferAggregate.push_back(*netPacket);
			}else if (dst.compare(SINK_NETWORK_ADDRESS) == 0 && isSink) {
				trace() << "Node " << self << " Processing Data Packet \n";
				toApplicationLayer(decapsulatePacket(netPacket));
			}
			break;	
		}

   case INITIAL_CENTROID_ADV_PACKET: {
                if (!isInitialCentroid && !isSink) {
                       ICInfo rec;
		       rec.src = atoi(netPacket->getSource());
		       rec.rssi = rssi;
		       rec.chX = netPacket->getChX();  // Save position
		       rec.chY = netPacket->getChY();
		       ICcandidates.push_front(rec);
		       numICHeard++;
		       //icCounter=6;
		       globalInitialICReached = true;
		       trace() << "node: "<< self << " icCounter: " << icCounter;
                    if (numICHeard >= K && !alreadyGaveUp) {
                        cancelTimer(SELECT_IC);
                        alreadyGaveUp = true;
                    }
                }
                break;
            }
		case NEW_INITIAL_CENTROID_ADV_PACKET: {
		    if (!isNewInitialCentroid && !isSink) {
			// Store IC info
			ICInfo rec;
			rec.src = atoi(netPacket->getSource());
			rec.rssi = rssi;
			rec.chX = netPacket->getChX();
			rec.chY = netPacket->getChY();
			ICcandidates.push_front(rec);
			
			// 🎯 CRITICAL: Sync iteration numbers from packet
			int packetSubIter = netPacket->getSubIteration();
			int packetKmeansIter = netPacket->getKmeansIteration();
			
			if (packetSubIter > 0) {
			    subkmeansIteration = packetSubIter;
			}
			if (packetKmeansIter > 0) {
			    kmeansIteration = packetKmeansIter;
			}
			
			trace() << "👁️‍🗨️️ Synced: kmeansIter=" << kmeansIteration 
				<< ", subIter=" << subkmeansIteration 
				<< " from Node " << rec.src;
			
			if (numICHeard >= K && !alreadyGaveUp) {
			    cancelTimer(SELECT_IC);
			    alreadyGaveUp = true;
			}
		    }
		    break;
		}
		case MEMBER_JOIN_PACKET: {
		    string dst(netPacket->getDestination());
		    if (isInitialCentroid && dst.compare(SELF_NETWORK_ADDRESS) == 0) {
			int id = atoi(netPacket->getSource());
			double x = netPacket->getMemberX();
			double y = netPacket->getMemberY();
			double dx = myX - x, dy = myY - y;
			double realDist = sqrt(dx*dx + dy*dy);
			
			// Estimate distance from RSSI
			double A = -55.0;
			double n = 2.0;
			double estDist = pow(10.0, (A - rssi ) / (10 * n));

			MemberInfo m;
			m.id = id;
			m.x = x;
			m.y = y;
			m.euclideanDistance = realDist;
			m.rssiEstDistance = estDist;
			members.push_back(m);
			
			// NEW: Store member energy and distance for weighted CH election
			int memberEnergy = netPacket->getMemberEnergy();
			int memberDistance = netPacket->getMemberDistance();
			memberEnergyMap[id] = memberEnergy;
			memberDistanceMap[id] = memberDistance;

			// 🔥 ADD THIS VERIFICATION TRACE
			trace() << "🔍 IC " << self << " Member " << id 
				<< " | RealDist=" << realDist << "m" 
				<< " | ReportedDist=" << memberDistance << "m"
				<< " | Diff=" << abs(realDist - memberDistance) << "m";

			trace() << "📊 IC " << self << " ADDED Member " << id
				<< " at (" << x << "," << y << ") "
				<< "[Real=" << realDist << "m | RSSI Est=" << estDist << "m]";
				
			trace() << "📊📊📊📊 New_IC " << self << " stored Member " << id 
				<< " | Energy=" << memberEnergy << "J" 
				<< " | Distance=" << memberDistance << "m";
		    }
		    break;
		}
			case INITIAL_CENTROID_ADV_PACKET_NEW: {
			            
             if (isSink) {
                trace() << "isSink is skipping";
                break;
             }
			    int chId = atoi(netPacket->getSource());

			    // =====================================================
			    // 🔥 IMMEDIATE BID — KNOWN DESTINATION
			    // =====================================================
			    // If node already knows its CH (electedCH >= 0), send JOIN immediately
			    if (!isSink && !isCurrentCH && electedCH >= 0) {
				if (chId == electedCH) {
				    // This is my pre-determined CH - send JOIN immediately
				    myClusterCH = electedCH;
				    hasCH       = true;
				    isOrphan    = false;

				    myCH.chId = electedCH;
				    myCH.rssi = rssi;
				    myCH.x    = netPacket->getChX();
				    myCH.y    = netPacket->getChY();

				    trace() << "⚡ IMMEDIATE BID: Node " << self
					    << " sending JOIN to known CH " << electedCH;

				    setTimer(SEND_MEMBER_JOIN, uniform(0.01, 0.05));
				    break;
				} else {
				    // Ignore other CHs since I already have a destination
				    trace() << "⏭️ Node " << self
					    << " ignoring CH " << chId
					    << " (already committed to CH " << electedCH << ")";
				    break;
				}
			    }

				// 🎯 SIMPLE LOGIC: Check if I have cluster membership
				if (finalMemberList.empty()) {
				    // ❌ No cluster membership - become orphan
				    isOrphan = true;
				    trace() << "🔄 Node " << self << " has no cluster membership, becoming ORPHAN";
				    
				    // Collect CH candidates for orphan recovery
				    CHInfo info;
				    info.chId = chId;
				    info.rssi = rssi;
				    info.x    = netPacket->getChX();
				    info.y    = netPacket->getChY();

				    bool exists = false;
				    for (auto &c : CHcandidates) {
					if (c.chId == info.chId) {
					    if (info.rssi > c.rssi)
						c.rssi = info.rssi;
					    exists = true;
					    break;
					}
				    }
				    if (!exists) {
					CHcandidates.push_back(info);
					trace() << "📡 Orphan " << self << " stored CH candidate " << chId;
				    }
				    
				    // 🔥 SEND JOIN REQUEST IMMEDIATELY (not in TDMA!)
				    //myClusterCH = chId;
				    //electedCH = chId;
				    //hasCH = true;
				    //isOrphan = false;
				    
				    // Schedule JOIN to this CH
				    if (!orphanLateJoinScheduled) {
					orphanLateJoinScheduled = true;
					setTimer(ORPHAN_LATE_JOIN, uniform(0.6, 0.8));
					trace() << "📨 Orphan " << self << " sending immediate JOIN to CH " << chId;
				    }
				    
				    break;
				}
			    // ✅ I have cluster membership - check if this CH is mine
			    bool imTrueMember = false;
			    for (int memberId : finalMemberList) {
				if (memberId == chId) {
				    imTrueMember = true;
				    break;
				}
			    }

			    if (!imTrueMember) {
				trace() << "🗑️ Node " << self << " ignoring CH " << chId 
					<< " (not in my cluster)";
				break;
			    }

			    // 🔥 This is my legitimate CH - send JOIN immediately
			    myClusterCH = chId;
			    electedCH   = chId;
			    hasCH       = true;
			    isOrphan    = false;

			    myCH.chId = chId;
			    myCH.rssi = rssi;
			    myCH.x    = netPacket->getChX();
			    myCH.y    = netPacket->getChY();

			    trace() << "🎯 Node " << self << " sending JOIN to CH " << chId;

			    setTimer(SEND_MEMBER_JOIN, uniform(0.02, 0.08));
			    break;
			}
case MEMBER_JOIN_PACKET_NEW: {
    string dst(netPacket->getDestination());
    int senderId = atoi(netPacket->getSource());
    
    if (isCurrentCH && dst == SELF_NETWORK_ADDRESS) {

        // ✅ FINAL, FROZEN MEMBERSHIP (LEACH-style)
        finalClusterMembers.insert(senderId);

        memberEnergyMap[senderId]   = netPacket->getMemberEnergy();
        memberDistanceMap[senderId] = netPacket->getMemberDistance();
        
        trace() << "✅ CH " << self
                << " accepted JOIN from " << senderId
                << " | Energy=" << memberEnergyMap[senderId] << "J"
                << " | Dist=" << memberDistanceMap[senderId] << "m"
                << " | Total members=" << finalClusterMembers.size();
   
                
         // ===============================
        // 🔥 TDMA FIX FOR ORPHAN LATE JOIN
        // ===============================
        if (std::find(tdmaSchedule.begin(),
                      tdmaSchedule.end(),
                      senderId) == tdmaSchedule.end()) {

            tdmaSchedule.push_back(senderId);
            clusterLength = tdmaSchedule.size();

            trace() << "📅 CH " << self
                    << " added TDMA slot for node " << senderId
                    << " | Slots=" << clusterLength;
        }
    }
    break;
}
	case NEW_MEMBER_JOIN_PACKET: {
	    string dst(netPacket->getDestination());
	    if (isNewInitialCentroid && dst.compare(SELF_NETWORK_ADDRESS) == 0) {
		int id = atoi(netPacket->getSource());
		double x = netPacket->getMemberX();
		double y = netPacket->getMemberY();
		double dx = myX - x, dy = myY - y;
		double realDist = sqrt(dx*dx + dy*dy);
		
		// Estimate distance from RSSI
		double A = -55.0;
		double n = 2.0;
		double estDist = pow(10.0, (A - rssi ) / (10 * n));

		MemberInfo m;
		m.id = id;
		m.x = x;
		m.y = y;
		m.euclideanDistance = realDist;
		m.rssiEstDistance = estDist;
		members.push_back(m);
		
		// Store member energy and distance for weighted CH election
		int memberEnergy = netPacket->getMemberEnergy();
		int memberDistance = netPacket->getMemberDistance();
		memberEnergyMap[id] = memberEnergy;
		memberDistanceMap[id] = memberDistance;

		// 🔥 FIXED LOG MESSAGE: Show DistToIC instead of DistToSink
		trace() << "📊 New_IC " << self << " ADDED Member " << id
		        << " at (" << x << "," << y << ") "
		        << "[Real=" << realDist << "m | RSSI Est=" << estDist << "m] "
		        << "| Energy=" << memberEnergy << "J | DistToIC=" << memberDistance << "m";
	    }
	    break;
	}
		    // 🔹 MODIFIED: FINAL_CH_ELECTION_PACKET to update currentICs
            case FINAL_CH_ELECTION_PACKET: {
            
             if (isSink) {
                trace() << "isSink in DECIDE_IC  : already IC for iter=" << subkmeansIteration << " — skipping";
                break;
             }
                 /*if (netPacket->getSubIteration()) {
                subkmeansIteration++;
               
                }
                if (netPacket->getKmeansIteration()) {
                kmeansIteration = ((subkmeansIteration - 1) / 5) + 1;
                }*/
                subkmeansIteration = netPacket->getSubIteration();
                kmeansIteration = netPacket->getKmeansIteration();
                
                trace() << "📨 Node " << self << " received election at subiteration " << subkmeansIteration << " k-means curretIteration number is: "<< kmeansIteration
                        << " - elected: " << netPacket->getElectedNodeId();              

                // 🔹 UPDATE: Track who is IC (even if not me)
                // (You’ll also do this in DECIDE_IC — this is backup)

                if (netPacket->getElectedNodeId() == self && !isSink) {
                    trace() << "🎉 Node " << self << " ELECTED for next subiteration! Setting isNextIC = true";
                    isNextIC = true;
                    if (mobility) {
                        chX = mobility->getLocation().x;
                        chY = mobility->getLocation().y;
                        trace() << " newtryingtogetIC " << self << " is at (" << chX << ", " << chY << ")";
                    } else {
                        trace() << "❌ newtryingtogetIC " << self << " could NOT access mobilityManager!";
                    }
                }
// 🎯 GLOBAL IC SET SYNCHRONIZATION (ALL NODES MUST USE THIS)
int currentKIter = kmeansIteration;
int currentSubIter = (subkmeansIteration - 1) % 5; // 0-4 index

// Ensure array is properly sized (all nodes do this identically)
if (iterationICs.size() <= currentKIter) {
    iterationICs.resize(currentKIter + 1);
}
if (iterationICs[currentKIter].size() <= 4) { // Always 5 sub-iterations
    iterationICs[currentKIter].resize(5);
}

// 🎯 KEY FIX: Use ONLY the elected IC from the packet (not local candidates)
std::set<int> currentSet;
currentSet.insert(netPacket->getElectedNodeId()); // ONLY trust the packet

// 🎯 ALWAYS store at the correct position
iterationICs[currentKIter][currentSubIter] = currentSet;

// 🎯 PRINT ALL ITERATIONS FROM 1 TO CURRENT
std::stringstream ss;
ss << "📊 COMPLETE IC HISTORY:\n";
for (int iter = 1; iter <= kmeansIteration; iter++) {
    if (iter < iterationICs.size() && !iterationICs[iter].empty()) {
        ss << "  ITERATION " << iter << ": {";
        
        // Print all sub-iterations for this iteration
        bool firstSub = true;
        for (int sub = 0; sub < 5; sub++) {
            if (sub < iterationICs[iter].size() && !iterationICs[iter][sub].empty()) {
                if (!firstSub) ss << ", ";
                ss << "{";
                bool firstId = true;
                for (int id : iterationICs[iter][sub]) {
                    if (!firstId) ss << ",";
                    ss << id;
                    firstId = false;
                }
                ss << "}";
                firstSub = false;
            }
        }
        ss << "}\n";
    }
}
trace() << ss.str();

		//important part is isKMeansPhase
                if(!isInKMeansPhase && !globalStabilityReached) {
                setTimer(DECIDE_IC, 2.5);
                }
                break;
            }
case STABLE_VOTE_PACKET: {

            if (isSink) {
                trace() << "isSink in DECIDE_IC  : already IC for iter=" << subkmeansIteration << " — skipping";
                break;
            }
    trace() << "🌐 Node " << self << " received STABLE vote from IC " << netPacket->getElectedVoteId();
    
    afterMaxVoteCount = netPacket->getAfterMaxVoteCount();
    
    if(netPacket->getElectedVoteId()) {
    finalCount++;
    }
    if (globalStabilityReached || isSink) break;



    trace() << "🗳️ Total stable ICs (iteration 6): " << afterMaxVoteCount;
    trace() << "👋️ Total stable ICs (iteration 6): " << finalCount;

    // ✅ Trigger global stability when K votes received
    if (afterMaxVoteCount >= K || finalCount >= K) {
        trace() << "🎉 GLOBAL STABILITY ACHIEVED at iteration 6!";
        globalStabilityReached = true;
        clustersStable = true;
        g_iterEndSent = true;

        // Broadcast final end
        auto *global = new InitialCentroidPacket("ITER_END", NETWORK_LAYER_PACKET);
        global->setInitialCentroidPacketKind(ITERATION_END_PACKET);
        global->setSource(SELF_NETWORK_ADDRESS);
        global->setDestination(BROADCAST_NETWORK_ADDRESS);
        global->setElectedGlobalId(self);
        toMacLayer(global, BROADCAST_MAC_ADDRESS);
    }
    break;
}
       case ITERATION_END_PACKET: {
                 
            if (isSink) {
                trace() << "isSink in DECIDE_IC  : already IC for iter=" << subkmeansIteration << " — skipping";
                break;
            }
                 
		    if (netPacket->getElectedGlobalId()) {
		    if(isFinalIC) {
		    trace() << " print my self id " << netPacket->getElectedGlobalId();
		    		    setTimer(PRINT_MEMBERS,uniform(0.2, 0.3)); 
		    }
		    }
		    globalStabilityReached=true;
		    trace() << " this is my globalId : " << self;
		    //}
		    if(globalStabilityReached) {
		    trace() << "🌍  Node " << self << " global Stability Reached " ;
		    clustersStable = true;

		    }
		    break;
		    }
case ITERATION_END_PACKET_FOR_MATCH: {
    // 🎯 DEBUG: Print packet contents
    if (isSink) {
                trace() << "isSink in DECIDE_IC  : already IC for iter=" << subkmeansIteration << " — skipping";
                break;
            }
            
    int sourceId = atoi(netPacket->getSource());
    trace() << "📦 ITERATION_END_PACKET_FOR_MATCH received";
    trace() << "   stableICCount: " << netPacket->getStableICCount();
    
    // Extract stable ICs
    int stableCount = netPacket->getStableICCount();
    std::set<int> stableICs;
    
    for (int i = 0; i < stableCount && i < MAX_STABLE_ICS; i++) {
        int icId = netPacket->getStableICIds(i);
        stableICs.insert(icId);
        trace() << "   Stable IC[" << i << "]: " << icId;
    }
    
    // Get my ID as integer
    int myIdInt = atoi(SELF_NETWORK_ADDRESS);  // or self if it's already int
    
    trace() << "🔍 Comparing: myIdInt=" << myIdInt 
            << ", stableICs size=" << stableICs.size();
    
    // Check if I'm in the set
    bool found = (stableICs.find(myIdInt) != stableICs.end());
    trace() << "🔍 Found in stable ICs? " << (found ? "YES" : "NO");
    
if (found) {
    isFinalIC = true;
    trace() << "🎉 I AM A ture for 2 times IC!" << self;
    if (!prevMemberIds.empty()) {
        finalMemberList = prevMemberIds;
        
        // 🔥 PRINT FINAL IC'S MEMBER LIST
        std::stringstream ss;
        ss << "📋 Final IC " << self << " MEMBER LIST (" 
           << finalMemberList.size() << " nodes): { ";
        for (size_t i = 0; i < finalMemberList.size(); i++) {
            ss << finalMemberList[i];
            if (i < finalMemberList.size() - 1) ss << " ";
        }
        ss << " }";
        trace() << ss.str();
         
        trace() << "📤 Final IC " << self << " broadcasted cluster membership to " 
                << finalMemberList.size() << " members";

        setTimer(PRINT_MEMBERS, uniform(0.3, 0.8));
    }
}
    globalStabilityReached=true;
    		    if(globalStabilityReached) {
		    trace() << "🌍  Node " << self << " global Stability Reached " ;
		    clustersStable = true;

		    }
    break;
}

case CLUSTER_MEMBERSHIP_PACKET: {
    // Check if I'm in this cluster BEFORE modifying finalMemberList
    int memberCount = netPacket->getMemberCount();
    bool imInCluster = false;
    
    // First, check if self is in the received membership list
    for (int i = 0; i < memberCount && i < MAX_MEMBERS; i++) {
        if (netPacket->getMemberIds(i) == self) {
            imInCluster = true;
            break;
        }
    }
    
    if (imInCluster) {
        // ✅ CLEAR existing list and store THIS cluster's membership
        finalMemberList.clear();
        for (int i = 0; i < memberCount && i < MAX_MEMBERS; i++) {
            finalMemberList.push_back(netPacket->getMemberIds(i));
        }
        hasClusterMembership = true;
        
        // Debug print
        std::string memberList = "{";
        for (size_t i = 0; i < finalMemberList.size(); i++) {
            if (i > 0) memberList += " ";
            memberList += std::to_string(finalMemberList[i]);
        }
        memberList += "}";
        trace() << "📥 Node " << self << " stored cluster membership in finalMemberList: " << memberList;
    }
    // If not in cluster, do nothing (don't append or modify finalMemberList)
    break;
}
case IC_COUNTER_PACKET: {

            if (isSink) {
                trace() << "isSink in DECIDE_IC  : already IC for iter=" << subkmeansIteration << " — skipping";
                break;
            }
    // ===============================
    // FINAL IC DECISION (ONLY PLACE)
    // ===============================
    if (netPacket->getFinalStop()) {

        if (globalInitialICReached) {
            trace() << "🔄 Duplicate FINAL ignored";
            break;
        }

        // Build FINAL IC list
        initialICs.clear();
        int count = netPacket->getStableICCount();

        for (int i = 0; i < count && i < MAX_STABLE_ICS; i++) {
            initialICs.insert(netPacket->getStableICIds(i));
        }

        globalInitialICReached = true;

        trace() << "🛑 iniFINAL received, ICs=" << initialICs.size();

        // Decide role ONLY ON FINAL
        if (initialICs.count(self)) {

            shouldBecomeIC = true;
            isInitialCentroid = true;
            kmeansIteration = 1;

            trace() << "👑 Node " << self << " is iniFINAL IC";

            setTimer(SEND_ADV, 1 + (self % 10) * 0.2);

        } else {

            shouldBecomeIC = false;
            isInitialCentroid = false;

            trace() << "🔵 Node " << self << " is regular node";

            setTimer(JOIN_IC, 3.0 + (self % 20) * 0.05);
        }

        break;
    }

    // ===============================
    // NORMAL IC COUNTER PHASE
    // ===============================
    if (!globalInitialICReached) {

        int recvCounter = netPacket->getIcCounter();
        int recvNode    = netPacket->getElectedNodeIC();

        if (recvCounter == icCounter + 1 &&
            initialICs.count(recvNode) == 0) {

            icCounter = recvCounter;
            initialICs.insert(recvNode);

            trace() << "🔄 Node " << self
                    << " updates IC counter=" << icCounter
                    << " IC=" << recvNode;

            if (icCounter < K) {
                setTimer(START_IC_TIMER, uniform(0.3, 0.8));
            }
        }

        if (icCounter >= K) {
            setTimer(FINAL_IC_TIMER, 0.0);
        }
    }

    break;
}
			case CH_ELECTION_PACKET: {	
			    setStateRx();
			    setPowerLevel(maxPower);
			    
			    hasCH = false;
			    endFormClus = false;
			    myCH = CHInfo();
			    //CHcandidates.clear();
			    
			    if (getTimer(START_SLOT) != 0) { 
				cancelTimer(START_SLOT);
			    }
			    if (!isCurrentCH) {
				cancelTimer(SETUP_TDMA);
				cancelTimer(START_SLOT);
			    }
			    
			    int elected = netPacket->getElectedCH(); 
			    if (elected == self) {
				// 🎯 I AM THE NEW CH
				isCurrentCH = true;
				myClusterCH = self;
				electedCH = self;
				chAdvertisementSent = false;
				
				centroidX = netPacket->getCentroidX();
				centroidY = netPacket->getCentroidY();
				trace() << "📍 SAVED CENTROID: (" << centroidX << ", " << centroidY << ")";
				
				std::stringstream ss;
				ss << "📋 Node " << self << " FINAL MEMBER LIST (" 
				   << finalMemberList.size() << " nodes): { ";
				for (int id : finalMemberList) {
				    ss << id << " ";
				}
				ss << "}";
				trace() << ss.str();
				
				trace() << "👑 Node " << self << " elected as CH - Will send ADV in 1.0s";
				setTimer(SEND_CH_ADV, uniform(1.00, 1.2));
				
				setTimer(CANCEL_SLOTS, 15.4);
				setTimer(WAKE_UP, 15.6);	
				setTimer(CH_REELECTION, roundLength);
			    }
			    else {
				// 🎯 CHECK IF I AM A MEMBER OF THIS ELECTED CH'S CLUSTER
				bool iAmMemberOfThisCluster = false;
				
				if (!finalMemberList.empty()) {
				    for (int memberId : finalMemberList) {
					if (memberId == elected) {
					    // This elected CH is in my cluster membership
					    // So I AM a member of this cluster - reset my CH info
					    iAmMemberOfThisCluster = true;
					    break;
					}
				    }
				}
				
				if (iAmMemberOfThisCluster) {
				    // ✅ I am a member of this cluster - reset my CH info to wait for new ADV
				    myClusterCH = -1;
				    electedCH = -1;
				    trace() << "🔄 🗽️🍄️Member " << self << " resetting CH info for my cluster's new CH " << elected;
				} else {
				    // ❌ This is not my cluster - ignore and keep my current CH info
				    trace() << "🗑️ Node " << self << " ignoring CH election " << elected << " (not my cluster)";
				}
			    }
			    
			    trace() << "📨 Node " << self << " received election, CH=" << elected 
				    << " (waiting for ADV)";
			    if(iamorphan) {
			    iamorphan = false;
			    hasCH = false;
			    iHaveSlot =false;
			    myClusterCH = -1;
			    electedCH= -1;
			    isOrphan = true;
			    //CHcandidates.clear();
			    trace()<< "I'm orphan node🐯️🐯️ " << self;
			    }
			    break;
			}
case TDMA_SCHEDULE_PACKET: {

            if (isSink) {
                trace() << "isSink in DECIDE_IC  : already IC for iter=" << subkmeansIteration << " — skipping";
                break;
            }
            
            		    // ✅ TRACE ENERGY EVERY ROUND (SINGLE BEST LOCATION)
			    ResourceManager* rm = getRM();
			    double currentEnergy = 0.0;
			    if (rm) {
				double initE = rm->par("initialEnergy").doubleValue();
				double spentE = rm->getSpentEnergy();
				currentEnergy = std::max(0.0, initE - spentE);
			    }
			    trace() << "🔋 Current energy of each Node from tdma " << self 
				    << " | Energy=" << currentEnergy << "J"
				    << " | isCH=" << isCurrentCH
				    << " | electedCH=" << electedCH;
            
            
         int tdmaCH = atoi(netPacket->getSource());
        // ✅ This is my cluster's TDMA - process it
        clusterLength = netPacket->getScheduleArraySize();
        bool iHaveSlot = false;
        
        for (int i = 0; i < netPacket->getScheduleArraySize(); i++) {
            if (netPacket->getSchedule(i) == self) {
                //iHaveSlot = true;
                setStateSleep();
                setTimer(START_SLOT, i * slotLength);
                trace() << "📅 Node " << self << " has TDMA slot " << i << " | CH=" << tdmaCH << "my electedCH is : "<< electedCH;
                break;
            }
        }
                                    if(electedCH <= 0) {
        				    // Schedule JOIN to this CH
				    if (!orphanLateJoinScheduled) {
					orphanLateJoinScheduled = true;
					setTimer(ORPHAN_LATE_JOIN, uniform(0.2, 0.5));
					trace() << "📨 Orphan " << self << " sending immediate JOIN to CH " << electedCH;
				    }
                                    }
   
    if (!isSink && !isCurrentCH) {
        setTimer(CANCEL_SLOTS, 15.4);
        setTimer(WAKE_UP, 15.6);
    }
    break;
}
/*case REJOIN_REQUEST_PACKET: {
    if (!isCurrentCH && !isSink) {
        int chId = atoi(netPacket->getSource());
        if (chId == myClusterCH || chId == electedCH) {
            // Missing node resends JOIN
            setTimer(SEND_MEMBER_JOIN, uniform(0.01, 0.05));
        }
    }
    break;
}*/
        }
    }
}

void initialCentroid::timerFiredCallback(int index)
{
    // 🎯 BLOCK TIMERS FROM PREVIOUS RUNS
    if (simTime().dbl() < 0.5 && index != START_ROUND) {
        trace() << "🔄 Skipping stale timer " << index << " from previous run";
        return;
    }
    
    switch (index) {

        case START_ROUND: {
        

            setStateRx();
            setPowerLevel(maxPower);
            ICcandidates.clear();
            prevMemberIds.clear();
            numICHeard = 0;
            endFormClus = false;
            alreadyGaveUp = false;
            hasJoinedCluster = false;
            isFinalIC = false;
            isInitialCentroid = false;
            isNewInitialCentroid = false;
            members.clear();
            Stability1 = false;
            Stability2 =false;
            shouldBecomeIC = false;
            unstable = false;
            unstableself = false;
            lastRoundIC=false;
            isNextIC=false;
            isInKMeansPhase = false;
            stableCount = 0;
            kmeansTime= 5.0;
            kmeansIterationhelp=1;
            
            			if (getTimer(START_SLOT) != 0) { 
				cancelTimer(START_SLOT);
			}
			
            // 🎯 RESET iteration control at start of each ROUND
	    globalIterationCount=0;
	    prevglobalIterationCount=0;
            subkmeansIteration = 0;
            kmeansIteration=0;
            clustersStable = false;
            stableVotedICs.clear();  // reset per round
            // 🔹 RESET STABILITY TRACKERS
            stableRounds.clear();
            currentICs.clear();
            stableCount = 0;
            isICNow =false;
            canActivate = false;
            //globalCounter=0;
            hasAttemptedElection = false;
            finalCount=0;
            // Reset iteration IC storage
            iterationICs.clear();
            iterationICs.resize(1); // Start with iteration 0
            iterationICs[0].resize(5); 
            lastIteration = -1; 
            globalStabilityReached=false;
            currentICsMembers.clear();
            currentICs.clear();
            selectedICs.clear();
            icArray.clear();
            finalMemberList.clear();
            afterMaxVoteCount = 0;
   
            isCurrentCH = false;
	
	    tdmaSchedule.clear();
            currentSlotIndex = 0;
	    slotsRemaining = 0;
	    finalSent=false;
	    finalICSequence.clear(); // ADD THIS
            finalListenIndex = 0;    // ADD THIS
            isMyTurnToListen = false;
            isFinalICNode = false;   // ADD THIS
            isFirstFinalIC = false;  // ADD THIS
            isOrphan = false;
   	 orphanLateJoinScheduled = false;
    
    	myCH = CHInfo();
	myClusterCH = -1;
	hasCH = false;
	isCurrentCH = false;
        joinScheduled=false;
        bool iHaveSlot = false;
        iamorphan=false;


            /*if (currentRound > lastRecordedRound) {
                globalCounter = 0;
                lastRecordedRound = currentRound;
                globalIterationCount = 0;
                trace() << "🔄 RESET: Global counter = 0";
                // 🔁 RESET GLOBAL STABILITY AT ROUND BOUNDARY
                //globalStabilityReached = false;
            }*/
                double currentTime = simTime().dbl();
                int currentRound = (int)((currentTime + 0.5) / roundLength);
            // 🎯 COMPREHENSIVE DEBUGGING WITH ITERATION INFO
            trace() << "🔍 DEBUG Node " << self << " Round " << currentRound 
                    << " | subIteration " << subkmeansIteration
                    << " | lastRoundIC=" << lastRoundIC
                    << " | isNextIC=" << isNextIC 
                    << " | currentRound=" << currentRound
                    << " | K=" << K;
                    
             //for getting the energy from resource manager
			ResourceManager* rm = getRM();
			if (rm) {
			    double initE   = rm->par("initialEnergy").doubleValue();
			    double spentE  = rm->getSpentEnergy();
			    double remainE = std::max(0.0, initE - spentE);

			    trace() << "Node " << self
				    << " InitE=" << initE << "J"
				    << " ResidualE=" << remainE << "J";
			} else {
			    trace() << "Node " << self << " could not access ResourceManager!";
			}
	if (kmeansIteration == 0 && currentRound == 0 && self != 0 && !finalSent) {
        icCounter = 0;
        initialICs.clear();
        globalInitialICReached = false;
        // random start to avoid collision
        setTimer(START_IC_TIMER, uniform(0.2,0.6));
        break;
    }
    //setTimer(START_ROUND, roundLength);
    break;
    }
case START_IC_TIMER: {

            if (isSink) {
                trace() << "isSink in DECIDE_IC  : already IC for iter=" << subkmeansIteration << " — skipping";
                break;
            }
            
    if (globalInitialICReached) break;
    if (icCounter >= K) break;
    if (initialICs.count(self)) break;   // already IC

    InitialCentroidPacket *pkt =
        new InitialCentroidPacket("IC_COUNTER_ADV", NETWORK_LAYER_PACKET);

    pkt->setInitialCentroidPacketKind(IC_COUNTER_PACKET);
    pkt->setElectedNodeIC(self);
    pkt->setIcCounter(icCounter + 1);
    pkt->setFinalStop(false);
    pkt->setByteLength(advPacketSize);

    toMacLayer(pkt, BROADCAST_MAC_ADDRESS);

    trace() << "📢 Node " << self
            << " sends IC counter=" << icCounter + 1;

    break;
}
case FINAL_IC_TIMER: {
    // ✅ PER-NODE guard (NO STATIC!)
    if (finalSent) break;
    
            if (isSink) {
                trace() << "isSink in DECIDE_IC  : already IC for iter=" << subkmeansIteration << " — skipping";
                break;
            }

    // CRITICAL: Ensure we have exactly K ICs before broadcasting
    // icCounter should be K, and initialICs should contain exactly K unique IDs
    if (icCounter >= K && initialICs.size() == K) {
        InitialCentroidPacket *pkt =
            new InitialCentroidPacket("FINAL_IC_DONE", NETWORK_LAYER_PACKET);

        pkt->setInitialCentroidPacketKind(IC_COUNTER_PACKET); // Use the correct kind for FINAL
        pkt->setFinalStop(true); // Mark this as the final packet
        pkt->setIcCounter(K); // Include the final counter value

        // CRITICAL: Pack the definitive list of K ICs into the packet
        pkt->setStableICCount(initialICs.size()); // Set the count to K
        int idx = 0;
        for (int icId : initialICs) { // Iterate through the K ICs in initialICs
            pkt->setStableICIds(idx, icId); // Pack each IC ID into the array field
            idx++;
            if (idx >= MAX_STABLE_ICS) { // Safety check against buffer overflow
                trace() << "⚠️ Node " << self << " hit MAX_STABLE_ICS limit (" << MAX_STABLE_ICS << ") while packing FINAL_IC_DONE. Only packed " << idx << " ICs.";
                break; // Stop packing if we hit the limit
            }
        }

        pkt->setByteLength(advPacketSize); // Set appropriate packet size

        toMacLayer(pkt, BROADCAST_MAC_ADDRESS);
        finalSent = true; // Mark that THIS node has sent the final packet
        finalSentCount++;

        trace() << "🎯 Node " << self << " broadcasting FINAL_IC_DONE with K=" << K << " ICs: {";
        for (int id : initialICs) trace() << id << " "; // Print the list being sent
        trace() << "}";

    } else {
        trace() << "⚠️ Node " << self << " iniFINAL_IC_TIMER fired but icCounter=" << icCounter
                << " or initialICs.size()=" << initialICs.size() << " (expected K=" << K << "). Not broadcasting.";
        // Potentially log or handle the error state where the election didn't produce K ICs correctly
    }
    break;
}

  case SELECT_IC: {
            setStateRx();
            setPowerLevel(maxPower);
            setTimer(LISTENING_END, 0.4);
                            trace()<< " 💤️SELECT_IC,0.2 in final_ch_selection";
            break;
        }

case LISTENING_END: {
    trace() << "✅ Listening window ended";
    break;
}
case DECIDE_IC: {

    // -----------------------------
    // 🛑 HARD GUARDS
    // -----------------------------
    if (isSink) break;
    if (globalStabilityReached) break;

    // -----------------------------
    // 🎯 SAFETY: kmeansIteration MUST start from 1
    // -----------------------------
    if (kmeansIteration < 1) {
        kmeansIteration = 1;
    }

    // =====================================================
    // 🎯 SUB-ITERATION NORMALIZATION (EQUATION FORM)
    // =====================================================
    // Required minimum sub-iteration = 5 × kmeansIteration
    int requiredSubIter = 5 * kmeansIteration;

    if (subkmeansIteration < requiredSubIter) {
        trace() << "🔧 Normalizing subkmeansIteration "
                << subkmeansIteration << " → "
                << requiredSubIter
                << " (kmeansIteration=" << kmeansIteration << ")";
        subkmeansIteration = requiredSubIter;
    }

    // -----------------------------
    // 🔢 TRACE (DEBUG & VERIFICATION)
    // -----------------------------
    trace() << "🔢 DECIDE_IC: kmeansIter="
            << kmeansIteration
            << ", subIter="
            << subkmeansIteration;

    // -----------------------------
    // 🎯 IC SELECTION LOGIC (UNCHANGED)
    // -----------------------------
    if (isNextIC) {
        shouldBecomeIC = true;
        trace() << "✅ Node " << self << " SELECTED (isNextIC)";
    }
    else if (unstableself) {
        shouldBecomeIC = true;
        trace() << "✅ Node " << self << " SELECTED (unstable re-entry)";
    }
    else if (lastRoundIC == self) {
        shouldBecomeIC = true;
        trace() << "✅ Node " << self << " SELECTED (continuity)";
    }
    else {
        shouldBecomeIC = false;
    }

    // -----------------------------
    // 🎯 ACTION
    // -----------------------------
    if (shouldBecomeIC) {
        isNewInitialCentroid = true;

        trace() << "🎯 Node " << self
                << " ELECTED IC @ kmeansIter="
                << kmeansIteration
                << ", subIter="
                << subkmeansIteration;

        // ADV is now synchronized by iteration math
        setTimer(SEND_ADV_NEW, uniform(0.5, 1.5));
    }
    else {
        setTimer(JOIN_IC_NEW, 3.5);
    }

    // -----------------------------
    // 🔄 RESET ONE-SHOT FLAGS
    // -----------------------------
    lastRoundIC = false;
    unstableself = false;
    isNextIC = false;

    break;
}

	case SEND_ADV: {
	        
	        if (!globalInitialICReached) {
        trace() << "❌ SEND_ADV blocked (FINAL not reached)";
        break;
    }

    if (!initialICs.count(self)) {
        trace() << "❌ SEND_ADV blocked (not FINAL IC)";
        break;
    }

    trace() << "📡 IC " << self << " sending ADV";
		    InitialCentroidPacket *adv = new InitialCentroidPacket("ADV",NETWORK_LAYER_PACKET);
		    adv->setInitialCentroidPacketKind(INITIAL_CENTROID_ADV_PACKET);
		    adv->setChX(myX);
		    adv->setChY(myY);
		    adv->setSource(SELF_NETWORK_ADDRESS);
		    adv->setDestination(BROADCAST_NETWORK_ADDRESS);
		    adv->setByteLength(advPacketSize);
		    toMacLayer(adv, BROADCAST_MAC_ADDRESS);		

		    trace() << "📡 Node in SEND_ADV  " << self << " sent ADV at (" << myX << "," << myY << ") for subiteration " << subkmeansIteration;
		    setTimer(RUN_KMEANS,kmeansTime);
		    trace() << "Decide_IC k-means  is done now";
                    //setTimer(DECIDE_IC, 0.5);

	    break;
    }
case SEND_ADV_NEW: {
    if (isNewInitialCentroid && !clustersStable) {
        InitialCentroidPacket *adv = new InitialCentroidPacket("ADV", NETWORK_LAYER_PACKET);
        adv->setInitialCentroidPacketKind(NEW_INITIAL_CENTROID_ADV_PACKET);
        adv->setChX(myX);
        adv->setChY(myY);
        
        // 🎯 CRITICAL: Add iteration numbers
        adv->setSubIteration(subkmeansIteration);
        adv->setKmeansIteration(kmeansIteration);
        
        adv->setSource(SELF_NETWORK_ADDRESS);
        adv->setDestination(BROADCAST_NETWORK_ADDRESS);
        adv->setByteLength(advPacketSize);
        toMacLayer(adv, BROADCAST_MAC_ADDRESS);
        
        trace() << "📡 Node " << self << " sent ADV for kmeansIter=" 
                << kmeansIteration << ", subIter=" << subkmeansIteration;
        setTimer(RUN_KMEANS, kmeansTime);
    }
    break;
}
    
	case JOIN_IC: {
	    if (!ICcandidates.empty()) {
		// ... existing candidate printing and selection ...
		
		ICInfo best = *ICcandidates.begin();
		trace() << "✅ Node " << self << " SELECTING IC " << best.src
		        << " (RSSI=" << best.rssi << "dBm) for subiteration " << subkmeansIteration;
		        
		// Get current energy
		ResourceManager* rm = getRM();
		currentEnergy = 0.0;
		if (rm) {
		    double initE = rm->par("initialEnergy").doubleValue();
		    double spentE = rm->getSpentEnergy();
		    currentEnergy = std::max(0.0, initE - spentE);
		}

		// Calculate CORRECT distance to IC
		double dx = myX - best.chX;
		double dy = myY - best.chY;  // ✅ Fixed: use best.chY
		double distToIC = sqrt(dx*dx + dy*dy);
		if (distToIC < 0.1) distToIC = 0.1;

		InitialCentroidPacket *join = new InitialCentroidPacket("JOIN", NETWORK_LAYER_PACKET);
		join->setInitialCentroidPacketKind(MEMBER_JOIN_PACKET);
		join->setByteLength(joinPacketSize);
		join->setSource(SELF_NETWORK_ADDRESS);
		
		stringstream dst;
		dst << best.src;
		join->setDestination(dst.str().c_str());
		
		join->setMemberX(myX);
		join->setMemberY(myY);
		//join->setEuclideanDistance(distToIC);
		join->setMemberEnergy(currentEnergy); 
		join->setMemberDistance(distToIC);  // ✅ Send correct IC distance
		
		toMacLayer(join, BROADCAST_MAC_ADDRESS);

		ICcandidates.clear();
		
		trace() << "'📍' Node " << self << " Sent JOIN to IC " << best.src
		        << " (RSSI=" << best.rssi << "dBm | DistToIC=" << distToIC << "m)";
		trace() << "📡 Node " << self << " joined IC " << best.src
		        << " | Energy=" << currentEnergy << "J"
		        << " | DistToIC=" << distToIC << "m";
	    }
	    break;
	}
	case JOIN_IC_NEW: {
	    trace() << "Clearing the previous Node ICcandidates list now new one will run";
	    if (!clustersStable && !ICcandidates.empty()) {
		// 🔍 Print all candidates before sorting
		trace() << "📋 Node " << self << " ICcandidates list for subiteration " << subkmeansIteration << ":";
		for (const auto& ic : ICcandidates) {
		    trace() << "    IC " << ic.src 
		            << " at (" << ic.chX << "," << ic.chY 
		            << ") RSSI=" << ic.rssi << "dBm";
		}

		// Sort by strongest RSSI
		ICcandidates.sort(cmpRssi);

		// 🏆 Show who will be chosen
		ICInfo best = *ICcandidates.begin();
		trace() << "✅ Node JOIN_IC_NEW " << self << " SELECTING IC " << best.src
		        << " (RSSI=" << best.rssi << "dBm) for subiteration " << subkmeansIteration;

		// Get current energy
		ResourceManager* rm = getRM();
		double currentEnergy = 0.0;
		if (rm) {
		    double initE = rm->par("initialEnergy").doubleValue();
		    double spentE = rm->getSpentEnergy();
		    currentEnergy = std::max(0.0, initE - spentE);
		}

		InitialCentroidPacket *join = new InitialCentroidPacket("JOIN", NETWORK_LAYER_PACKET);
		join->setInitialCentroidPacketKind(NEW_MEMBER_JOIN_PACKET);
		join->setByteLength(joinPacketSize);
		join->setSource(SELF_NETWORK_ADDRESS);
		
		stringstream dst;
		dst << best.src;
		join->setDestination(dst.str().c_str());
		
		join->setMemberX(myX);
		join->setMemberY(myY);

		// 🔥 CALCULATE CORRECT DISTANCE TO IC
		double dx = myX - best.chX;
		double dy = myY - best.chY;  // ✅ Fixed: use best.chY
		double distToIC = sqrt(dx*dx + dy*dy);
		if (distToIC < 0.1) distToIC = 0.1;

		//join->setEuclideanDistance(distToIC);
		join->setMemberEnergy(currentEnergy); 
		join->setMemberDistance(distToIC);  // ✅ Send correct distance
		
		toMacLayer(join, BROADCAST_MAC_ADDRESS);

		hasJoinedCluster = true;
		endFormClus = true;

		trace() << "'📍' Node " << self << " Sent JOIN to IC " << best.src
		        << " (RSSI=" << best.rssi << "dBm | DistToIC=" << distToIC << "m) for subiteration " << subkmeansIteration;
		ICcandidates.clear();
		
		trace() << "📡 Node " << self << " joined IC " << best.src
		        << " | Energy=" << currentEnergy << "J"
		        << " | DistToIC=" << distToIC << "m";
	    }
	    break;
	}
case PRINT_MEMBERS: {

    if (!isFinalIC || weightedElectionDone) break;
    weightedElectionDone = true;
    
    
        // 🔥 NEW: BROADCAST COMPLETE CLUSTER MEMBERSHIP TO ALL NODES
        InitialCentroidPacket *membershipPkt = new InitialCentroidPacket("CLUSTER_MEMBERSHIP", NETWORK_LAYER_PACKET);
        membershipPkt->setInitialCentroidPacketKind(CLUSTER_MEMBERSHIP_PACKET);
        membershipPkt->setSource(SELF_NETWORK_ADDRESS);
        membershipPkt->setDestination(BROADCAST_NETWORK_ADDRESS);
        membershipPkt->setByteLength(advPacketSize);
        
        // Send complete cluster membership (including self)
        membershipPkt->setMemberCount(finalMemberList.size());
        for (size_t i = 0; i < finalMemberList.size() && i < MAX_MEMBERS; i++) {
            membershipPkt->setMemberIds(i, finalMemberList[i]);
        }
        
        toMacLayer(membershipPkt, BROADCAST_MAC_ADDRESS);



    trace() << "🎯 FINAL IC " << self << " performing weighted CH election";
    
    centroidX = myX;
    centroidY = myY;
    trace() << "📍 SAVED CENTROID: (" << centroidX << ", " << centroidY << ")";
    // -------------------------
    // SELF METRICS
    // -------------------------
    ResourceManager* rm = getRM();
    double myEnergy=0.0;
    if (rm) {
        double initE = rm->par("initialEnergy").doubleValue();
        double spentE = rm->getSpentEnergy();
        myEnergy = std::max(0.0, initE - spentE);
    }

    double dx = myX - 50.0;
    double dy = myY - 50.0;
    double myDistance = sqrt(dx*dx + dy*dy);

    double myScore = calculateWeightedScore(myEnergy, myDistance);
    int bestCH = self;
    double bestScore = myScore;

    trace() << "📊 SELF: Energy=" << myEnergy
            << "J | Dist=" << myDistance
            << "m | Score=" << myScore;

    // -------------------------
    // MEMBER EVALUATION
    // -------------------------
    for (int id : finalMemberList) {
        if (id == self) continue;

        int energy   = memberEnergyMap.count(id) ? memberEnergyMap[id] : 0.0;
        int distance = memberDistanceMap.count(id) ? memberDistanceMap[id] : 0.0;
        double score    = calculateWeightedScore(energy, distance);

        trace() << "📊 Member " << id
                << " | Energy=" << energy
                << "J | Dist=" << distance
                << "m | Score=" << score;

        if (score > bestScore) {
            bestScore = score;
            bestCH = id;
        }
    }

    electedCH = bestCH;

    // -------------------------
    // SELF WINS → BECOME CH
    // -------------------------
    if (electedCH == self) {

        isFinalIC   = false;
        isCurrentCH = true;
        currentCH   = self;
        myClusterCH = self;
        hasCH       = false;

        chAdvertisementSent = false;

        /*InitialCentroidPacket *pkt =
            new InitialCentroidPacket("CH_ELECTION_SELF", NETWORK_LAYER_PACKET);

        pkt->setInitialCentroidPacketKind(CH_ELECTION_PACKET);
        pkt->setElectedCH(self);
        pkt->setSource(SELF_NETWORK_ADDRESS);
        pkt->setDestination(BROADCAST_NETWORK_ADDRESS);
        pkt->setByteLength(advPacketSize);

	    // 🔥 INCLUDE CENTROID COORDINATES IN PACKET
    pkt->setCentroidX(centroidX);
    pkt->setCentroidY(centroidY);
    
        toMacLayer(pkt, BROADCAST_MAC_ADDRESS);*/


						setTimer(CANCEL_SLOTS, 15.4);
						setTimer(WAKE_UP, 15.6);	
				setStateRx();
				//levelTxPower(clusterPower);
				setTimer(SETUP_TDMA,uniform(0.2, 1.8));
				
				cancelTimer(CH_REELECTION);
				setTimer(CH_REELECTION, roundLength);
				
        trace() << "👑 Node " << self
                << " elected as CH with "
                << finalMemberList.size()
                << " members";

    }
    // -------------------------
    // SELF LOSES → ANNOUNCE CH
    // -------------------------
    else {

        isFinalIC   = false;
        isCurrentCH = false;
        currentCH   = electedCH;
        myClusterCH = electedCH;
        hasCH       = false;

        chAdvertisementSent = false;

        InitialCentroidPacket *pkt =
            new InitialCentroidPacket("CH_ELECTION", NETWORK_LAYER_PACKET);

        pkt->setInitialCentroidPacketKind(CH_ELECTION_PACKET);
        pkt->setElectedCH(electedCH);
        pkt->setSource(SELF_NETWORK_ADDRESS);
        pkt->setDestination(BROADCAST_NETWORK_ADDRESS);
        pkt->setByteLength(advPacketSize);
        
	    // 🔥 INCLUDE CENTROID COORDINATES IN PACKET
	    pkt->setCentroidX(centroidX);
	    pkt->setCentroidY(centroidY);
	    
			 int totalBytes = advPacketSize; // Keep as int (correct for byte count)
			totalBytes += (2 * sizeof(int)); // centroid coordinates

			// Convert to bits
			double bitsLength = totalBytes * 8.0; // Use double for precision

			// 🔥 MUST be double - this is the critical fix!
			double energyBit = (aggrConsumption / pow(10,9)) * bitsLength;
			powerDrawn(energyBit); // Now actually deducts real energy!

			trace() << "⚡ Energy consumed for CH_ELECTION: " 
				<< energyBit << "J (total bytes: " << totalBytes << ")";
    

        toMacLayer(pkt, BROADCAST_MAC_ADDRESS);

        trace() << "📢 Node " << self
                << " announced CH " << electedCH
                << " (score=" << bestScore << ")";
    }
    
    weightedElectionDone = false;
    break;
}
	case SEND_MEMBER_JOIN: {

	    trace() << "📤 Node " << self << " preparing SEND_MEMBER_JOIN";

	    // Safety guards
	    if (!hasCH || isCurrentCH || myClusterCH < 0) {
		trace() << "❌ SEND_MEMBER_JOIN blocked: hasCH=" << hasCH
		        << " isCurrentCH=" << isCurrentCH
		        << " myClusterCH=" << myClusterCH;
		break;
	    }

	    // ==============================
	    // COMPUTE ENERGY (ResourceManager)
	    // ==============================

	    ResourceManager* rm = getRM();
	    double currentEnergy = 0.0;

	    if (rm) {
		double initE  = rm->par("initialEnergy").doubleValue();
		double spentE = rm->getSpentEnergy();
		currentEnergy = std::max(0.0, initE - spentE);
	    } else {
		trace() << "⚠️ Node " << self << " could not access ResourceManager";
		currentEnergy = 0.0;
	    }

	    // ==============================
	    // COMPUTE DISTANCE TO CURRENT CH ✅
	    // ==============================
	    
	    double dx = myX - myCH.x;
	    double dy = myY - myCH.y;
	    
	    double distToCH = sqrt(dx*dx + dy*dy);
	    if (distToCH < 0.1) distToCH = 0.1;
            trace() << "📍 SAVED CENTROID: (" << centroidX << ", " << centroidY << ")";
	    // ==============================
	    // STORE INTO myCH
	    // ==============================

	    myCH.residualEnergy = currentEnergy;
	    myCH.distanceToSink = distToCH; // Reusing field for CH distance

	    trace() << "📊 Node " << self
		    << " JOIN metrics | Energy=" << currentEnergy
		    << "J | DistToCH=" << distToCH << "m"
		    << " | CH=" << myCH.chId
		    << " | RSSI=" << myCH.rssi;

	    // ==============================
	    // BUILD JOIN PACKET
	    // ==============================

	    InitialCentroidPacket *join =
		new InitialCentroidPacket("JOIN", NETWORK_LAYER_PACKET);

	    join->setInitialCentroidPacketKind(MEMBER_JOIN_PACKET_NEW);
	    join->setByteLength(joinPacketSize);
	    join->setSource(SELF_NETWORK_ADDRESS);

	    stringstream dst;
	    dst << myCH.chId;
	    join->setDestination(dst.str().c_str());

	    // Position
	    join->setMemberX(myX);
	    join->setMemberY(myY);

	    // Energy & distance to CH (not sink!)
	    join->setMemberEnergy(currentEnergy);
	    join->setMemberDistance(distToCH); // ✅ Send distance to CH

	    // Euclidean distance to CH (for verification)
	    //join->setEuclideanDistance(distToCH);

	    // ==============================
	    // SEND JOIN
	    // ==============================

	    toMacLayer(join, BROADCAST_MAC_ADDRESS);

	    trace() << "📨 Node " << self
		    << " Sent JOIN to CH " << myCH.chId
		    << " | RSSI=" << myCH.rssi
		    << " | DistToCH=" << distToCH
		    << " | Energy=" << currentEnergy;

	    break;
	}


case ORPHAN_LATE_JOIN: {

    if (!isOrphan) {
        orphanLateJoinScheduled = false;
        break;
    }

    if (CHcandidates.empty()) {
        trace() << "❌ ORPHAN " << self
                << " has no CH candidates — cannot join";
        orphanLateJoinScheduled = false;
        break;
    }

    // ✅ CORRECT comparator for CHInfo
    CHcandidates.sort(cmpRssiCH);
    CHInfo best = *CHcandidates.begin();

    myClusterCH = best.chId;

    trace() << "🎯 ORPHAN " << self
            << " selected CH " << myClusterCH
            << " RSSI=" << best.rssi;

    InitialCentroidPacket *join =
        new InitialCentroidPacket("ORPHAN_JOIN", NETWORK_LAYER_PACKET);

    join->setInitialCentroidPacketKind(MEMBER_JOIN_PACKET_NEW);
    join->setSource(SELF_NETWORK_ADDRESS);
    electedCH=myClusterCH;
    stringstream dst;
    dst << myClusterCH;
    join->setDestination(dst.str().c_str());
    join->setByteLength(joinPacketSize);

    // Energy
    ResourceManager* rm = getRM();
    double energy = 0.0;
    if (rm) {
        double initE  = rm->par("initialEnergy").doubleValue();
        double spentE = rm->getSpentEnergy();
        energy = std::max(0.0, initE - spentE);
    }

    // Distance to sink
    double dx = myX - 35.0;
    double dy = myY - 35.0;
    double dist = sqrt(dx*dx + dy*dy);

    //join->setMemberEnergy(energy);
    //join->setMemberDistance(dist);

    toMacLayer(join, BROADCAST_MAC_ADDRESS);

    // cleanup
    orphanLateJoinScheduled = false;
    isOrphan = false;

    trace() << "📨 ORPHAN " << self
            << " sent late JOIN to CH " << electedCH;
            
    hasCH = true;
    isOrphan = false;

    myCH.chId = myClusterCH;
    myCH.rssi = best.rssi;
    myCH.x    = best.x;
    myCH.y    = best.y;

    trace() << "✅ ORPHAN " << self
            << " committed CH " << myClusterCH
            << " (application routing ENABLED)";
    iamorphan=true;
    orphanLateJoinScheduled = false;
    //CHcandidates.clear();
    break;
}


case WAIT_FOR_JOINS: {
    if (isCurrentCH) {
        // 🔥 ADD SELF TO AUTHORITATIVE LIST IF MISSING
        bool hasSelfInAuth = false;
        for (int id : authoritativeMemberList) {
            if (id == self) {
                hasSelfInAuth = true;
                break;
            }
        }
        if (!hasSelfInAuth) {
            authoritativeMemberList.push_back(self);
            trace() << "🔧 CH " << self << " added self to authoritative list";
        }
        
        // 🔥 ALSO ADD SELF TO FINAL CLUSTER MEMBERS FOR NEXT ROUND
        // This ensures when we send ADV, self is included
        if (finalClusterMembers.find(self) == finalClusterMembers.end()) {
            finalClusterMembers.insert(self);
            trace() << "🔧 CH " << self << " added self to finalClusterMembers";
        }
        
        // 🔍 Print authoritative member list
        std::stringstream auth_ss;
        auth_ss << "📋 AUTHORITATIVE LIST (" << authoritativeMemberList.size() << "): { ";
        for (int id : authoritativeMemberList) {
            auth_ss << id << " ";
        }
        auth_ss << "}";
        trace() << auth_ss.str();
        
        // 🔍 Print current finalClusterMembers
        std::stringstream final_ss;
        final_ss << "📋 FINAL CLUSTER MEMBERS (" << finalClusterMembers.size() << "): { ";
        for (int id : finalClusterMembers) {
            final_ss << id << " ";
        }
        final_ss << "}";
        trace() << final_ss.str();
        
        // 🔍 Compare and append missing nodes (now including self in both lists)
        int appendedCount = 0;
        for (int id : authoritativeMemberList) {
            // Don't skip self here - we want self in finalClusterMembers for next round
            if (finalClusterMembers.find(id) == finalClusterMembers.end()) {
                finalClusterMembers.insert(id);
                trace() << "🔧 CH " << self << " appended missing member " << id;
                appendedCount++;
            }
        }
        
        if (appendedCount > 0) {
            trace() << "✅ CH " << self << " appended " << appendedCount << " missing members";
            
            std::stringstream updated_ss;
            updated_ss << "📋 UPDATED FINAL MEMBERS (" << finalClusterMembers.size() << "): { ";
            for (int id : finalClusterMembers) {
                updated_ss << id << " ";
            }
            updated_ss << "}";
            trace() << updated_ss.str();
        }
        
        // Proceed with TDMA setup
        setTimer(SETUP_TDMA, 0.5);
    }
    break;
}
case SEND_CH_ADV: {
    if (!isCurrentCH || chAdvertisementSent) {
        trace() << "❌ SEND_CH_ADV blocked: isCurrentCH=" << isCurrentCH 
                << ", chAdvertisementSent=" << chAdvertisementSent;
        break;
    }
    
    InitialCentroidPacket *adv = new InitialCentroidPacket("CH_ADV", NETWORK_LAYER_PACKET);
    adv->setInitialCentroidPacketKind(INITIAL_CENTROID_ADV_PACKET_NEW);
    adv->setSource(SELF_NETWORK_ADDRESS);
    adv->setDestination(BROADCAST_NETWORK_ADDRESS);
    adv->setByteLength(advPacketSize);
    adv->setChX(centroidX);
    adv->setChY(centroidY);
    
    trace() << "📍 SAVED CENTROID: (" << centroidX << ", " << centroidY << ")";
    
    // 🔥 STORE IN AUTHORITATIVE LIST (separate from finalMemberList)
    authoritativeMemberList.clear();
    for (int id : finalMemberList) {
        authoritativeMemberList.push_back(id);
    }
    
    // 📋 PRINT ORIGINAL FINAL MEMBER LIST
    std::stringstream ss1;
    ss1 << "📋 FINAL MEMBER LIST (" << finalMemberList.size() << " nodes): { ";
    for (int id : finalMemberList) {
        ss1 << id << " ";
    }
    ss1 << "}";
    trace() << ss1.str();
    
    // 📋 PRINT NEW AUTHORITATIVE MEMBER LIST
    std::stringstream ss2;
    ss2 << "📋 AUTHORITATIVE MEMBER LIST (" << authoritativeMemberList.size() << " nodes): { ";
    for (int id : authoritativeMemberList) {
        ss2 << id << " ";
    }
    ss2 << "}";
    trace() << ss2.str();
    
    // 🔥 CALCULATE TOTAL ENERGY INCLUDING ALL DATA
    // Base packet overhead
    double totalBytes = advPacketSize; // Base packet size
    
    // Add centroid coordinates (2 doubles)
    totalBytes += (2 * sizeof(int)); // centroidX + centroidY (8 bytes each = 16 bytes)
    
    // Convert to bits
    double bitsLength = totalBytes * 8.0;
    double energyBit = (aggrConsumption / pow(10,9)) * bitsLength;
    powerDrawn(energyBit);
    
    trace() << "⚡ Energy consumed for CH_ADV: " 
            << energyBit << "J (total bytes: " << totalBytes 
            << " = base(" << advPacketSize << ") + members("
            << ") + centroid(" << 2 * sizeof(double) << "))";
    
    toMacLayer(adv, BROADCAST_MAC_ADDRESS);
    chAdvertisementSent = true;
    
    trace() << "📢 CH " << self << " sent ADV with " << finalMemberList.size() 
            << " members (authoritative binding)";
    
    // 🎯 Wait for JOIN confirmations
    setTimer(WAIT_FOR_JOINS, 0.5);
    break;
}
case CH_REELECTION: {
    // 🔒 Guard logic
    if (!isCurrentCH || weightedElectionDone) {
        trace() << "🔒 CH_REELECTION guard blocked: isCurrentCH=" << isCurrentCH 
            << ", weightedElectionDone=" << weightedElectionDone;
        break;
    }
    weightedElectionDone = true;

    setStateRx();
    setPowerLevel(maxPower);
    endFormClus = false;
    clusterMembers.clear();
    
    if(isCurrentCH) {
        isCurrentCH=false;
        hasCH=false;
        trace()<<" isCurrentCH is joining as false now: "<< self;
    }
            
    if (getTimer(START_SLOT) != 0) cancelTimer(START_SLOT);
    cancelTimer(START_SLOT);
    cancelTimer(SETUP_TDMA);
    
    trace() << "🔁 CH " << self << " performing ROUND CH re-election";

    // -------------------------------------------------
    // SELF METRICS (USE DOUBLE FOR PRECISION)
    // -------------------------------------------------
    ResourceManager* rm = getRM();
    double myEnergy = 0.0;
    if (rm) {
        double initE  = rm->par("initialEnergy").doubleValue();
        double spentE = rm->getSpentEnergy();
        myEnergy = std::max(0.0, initE - spentE);
    }

    double dx = myX - centroidX;
    double dy = myY - centroidY;
    double myDistance = sqrt(dx*dx + dy*dy);
    if (myDistance < 0.1) myDistance = 0.1;
    trace() << "📍 SAVED CENTROID: (" << centroidX << ", " << centroidY << ")";
    
    double selfScore = calculateWeightedScore(myEnergy, myDistance);
    int bestCH = self;
    double bestScore = selfScore;

    trace() << "📊 SELF: Energy=" << myEnergy << "J, Dist=" << myDistance 
            << "m, Score=" << selfScore;

    // -------------------------------------------------
    // ✅ COLLECT ENERGY MAP STATISTICS (For Stale Detection)
    // -------------------------------------------------
    double avgMemberEnergy = 0.0;
    int validMemberCount = 0;
    int highEnergyMemberCount = 0;  // Members showing >150J (likely stale)
    int lowEnergyMemberCount = 0;   // Members showing <10J (realistic)
    
    for (int id : finalClusterMembers) {
        if (id == self) continue;
        double energy = memberEnergyMap.count(id) ? 
                       static_cast<double>(memberEnergyMap[id]) : 0.0;
        if (energy > 0.0) {
            avgMemberEnergy += energy;
            validMemberCount++;
            if (energy > 150.0) {
                highEnergyMemberCount++;
            }
            if (energy < 10.0) {
                lowEnergyMemberCount++;
            }
        }
    }
    if (validMemberCount > 0) {
        avgMemberEnergy /= validMemberCount;
    }
    
    // ✅ DETECT LOW ENERGY CH (<10J)
    bool lowEnergyCH = (myEnergy < 10.0);
    
    // ✅ DETECT STALE ENERGY PATTERN
    bool energyDataIsStale = (lowEnergyCH && avgMemberEnergy > 150.0);
    if (energyDataIsStale) {
        trace() << "⚠️ STALE ENERGY DETECTED! CH=" << myEnergy 
                << "J but avg member=" << avgMemberEnergy << "J";
        trace() << "⚠️ " << highEnergyMemberCount << "/" << validMemberCount 
                << " members show >150J (likely from initial JOIN)";
        trace() << "⚠️ Will skip unrealistic candidates (score diff >0.2)";
    } else if (lowEnergyCH) {
        trace() << "✅ Energy map appears realistic: CH=" << myEnergy 
                << "J, avg member=" << avgMemberEnergy << "J";
    }

    // -------------------------------------------------
    // STEP 1: DETECT LOW-ENERGY MODE (ALL NODES ≤ 5J)
    // -------------------------------------------------
     double LOW_ENERGY_ABSOLUTE = 7.0;
    bool allNodesLowEnergy = (myEnergy <= LOW_ENERGY_ABSOLUTE);
    
    for (int id : finalClusterMembers) {
        if (id == self) continue;
        double energy = memberEnergyMap.count(id) ? 
                       static_cast<double>(memberEnergyMap[id]) : 0.0;
        if (energy > LOW_ENERGY_ABSOLUTE) {
            allNodesLowEnergy = false;
            break;
        }
    }
    
    if (allNodesLowEnergy) {
        trace() << "🔋 LOW-ENERGY MODE: All nodes ≤ " << LOW_ENERGY_ABSOLUTE << "J";
    }

    // -------------------------------------------------
    // STEP 2: MEMBER EVALUATION (WITH STALE ENERGY FILTER)
    // -------------------------------------------------
    double MAX_REALISTIC_SCORE_DIFF = 0.2;  // ✅ YOUR THRESHOLD
    
    for (int id : finalClusterMembers) {
        if (id == self) continue;

        double energy   = memberEnergyMap.count(id) ? 
                         static_cast<double>(memberEnergyMap[id]) : 0.0;
        double distance = memberDistanceMap.count(id) ? 
                         static_cast<double>(memberDistanceMap[id]) : 0.0;
        
        // ✅ SKIP DEAD/INVALID
        if (energy <= 0.0 && distance <= 0.0) {
            trace() << "⚠️ Member " << id << " SKIPPED: DEAD/INVALID";
            continue;
        }
        
        double score = calculateWeightedScore(energy, distance);
        double scoreDiff = score - selfScore;
        
        // ✅ MINIMAL FIX: SKIP UNREALISTIC SCORE DIFFERENCE (>0.2 when CH is <10J)
        if (lowEnergyCH && scoreDiff > MAX_REALISTIC_SCORE_DIFF) {
            trace() << "⚠️ Member " << id << " SKIPPED: UNREALISTIC SCORE DIFF=" 
                    << scoreDiff << " (Energy=" << energy << "J likely STALE)";
            continue;  // Skip this candidate - unrealistic like Node 68 with 198J
        }
        
        trace() << "📊 Member " << id << ": Energy=" << energy 
                << "J, Dist=" << distance << "m, Score=" << score
                << " | Diff=" << scoreDiff;

        if (score > bestScore) {
            bestScore = score;
            bestCH = id;
        }
    }

    // -------------------------------------------------
    // STEP 3: DETERMINE RULE BASED ON ENERGY STATE
    // -------------------------------------------------
    double hysteresisThreshold = 1.0;  // ✅ DEFAULT: NORMAL MODE (nodes >5J)
    bool forceHandover = false;
    
    // 🔥 CASE 1: ANY NODE > 5J → Use 40% consumption rule + Hysteresis = 1.0
    if (!allNodesLowEnergy) {
        trace() << "⚡ NORMAL MODE: Using 40% consumption rule | Hysteresis = 1.0";
        
        double ENERGY_LOSS_FRACTION = 0.40;  // ✅ 40% (changed from 30%)
        double consumptionThreshold = 0.0;
        
        if (chTermEnergyCaptured && chTermStartEnergy > 0.0) {
            consumptionThreshold = chTermStartEnergy * (1.0 - ENERGY_LOSS_FRACTION);
            trace() << "🔋 40% Rule: CH_Start=" << chTermStartEnergy
                    << "J | Threshold(60% remaining)=" << consumptionThreshold 
                    << "J | Current=" << myEnergy << "J";
        } else {
            consumptionThreshold = myEnergy * 0.5;  // Fallback
        }
        
        // If CH consumed ≥40%, disqualify self
        if (chTermEnergyCaptured && myEnergy <= consumptionThreshold) {
            trace() << "⚠️ 40% RULE: Self ineligible → finding best member";
            forceHandover = true;
            
            // Re-scan for best member (excluding self) - WITH SAME FILTER
            bestCH = -1;
            bestScore = -1.0;
            for (int id : finalClusterMembers) {
                if (id == self) continue;
                double energy = memberEnergyMap.count(id) ? 
                               static_cast<double>(memberEnergyMap[id]) : 0.0;
                double distance = memberDistanceMap.count(id) ? 
                                 static_cast<double>(memberDistanceMap[id]) : 0.0;
                if (energy <= 0.0 && distance <= 0.0) continue;
                
                // ✅ Apply same unrealistic score filter
                double score = calculateWeightedScore(energy, distance);
                double scoreDiff = score - selfScore;
                if (lowEnergyCH && scoreDiff > MAX_REALISTIC_SCORE_DIFF) continue;
                
                if (score > bestScore) {
                    bestScore = score;
                    bestCH = id;
                }
            }
            if (bestCH == -1) {
                bestCH = self;
                bestScore = selfScore;
                forceHandover = false;
            }
        }
        
        // ✅ HYSTERESIS = 1.0 for normal mode (nodes >5J)
        hysteresisThreshold = 1.0;
    }
    // 🔥 CASE 2: ALL NODES ≤ 5J → Use hysteresis = 0.1 (NO 40% rule)
    else {
        trace() << "🔋 LOW-ENERGY MODE: Hysteresis = 0.1 (40% rule DISABLED)";
        // ✅ HYSTERESIS = 0.1 for low-energy mode (all nodes ≤5J)
        hysteresisThreshold = 0.1;
    }

    // -------------------------------------------------
    // STEP 4: APPLY DECISION
    // -------------------------------------------------
    if (bestCH != self && !forceHandover) {
        double improvement = bestScore - selfScore;
        
        if (improvement <= hysteresisThreshold) {
            trace() << "👑 HYSTERESIS: improvement=" << improvement 
                    << " ≤ " << hysteresisThreshold << " → CH " << self << " STAYS";
            bestCH = self;
        } else {
            trace() << "🔄 HANDOVER: improvement=" << improvement 
                    << " > " << hysteresisThreshold << " → " << self << " → " << bestCH;
        }
    } else if (forceHandover) {
        trace() << "🔄 FORCED: 40% rule → handover to " << bestCH;
    } else {
        trace() << "👑 CH " << self << " remains CH (best score)";
    }

    // Edge case
    if (bestCH == -1 || bestScore < 0.0) {
        bestCH = self;
        bestScore = selfScore;
        trace() << "⚠️ Emergency fallback: selected CH " << bestCH;
    }

    electedCH = bestCH;

    // -------------------------------------------------
    // EXECUTE DECISION
    // -------------------------------------------------
    if (electedCH == self) {
        trace() << "👑 CH " << self << " WON re-election | stays CH";

        if (rm && !chTermEnergyCaptured) {
            double initE = rm->par("initialEnergy").doubleValue();
            double spentE = rm->getSpentEnergy();
            chTermStartEnergy = std::max(0.0, initE - spentE);
            chTermEnergyCaptured = true;
            trace() << "🔋 CH Term Start | StartEnergy=" << chTermStartEnergy << "J";
        }

        isCurrentCH = true;
        hasCH = false;
        myClusterCH = self;
        electedCH = self;
        chAdvertisementSent = false;

        setTimer(CANCEL_SLOTS, 15.4);
        setTimer(WAKE_UP, 15.6);    
        setStateRx();
        setTimer(SETUP_TDMA, uniform(0.2, 0.6));
        
        cancelTimer(CH_REELECTION);
        setTimer(CH_REELECTION, roundLength);
        
        trace() << "📢 CH " << self << " re-announced itself as CH";

    } else {
        trace() << "🔻 CH " << self << " LOST re-election | New CH = " << electedCH;
        
        cancelTimer(SETUP_TDMA);
        cancelTimer(START_SLOT);
        
        isCurrentCH = false;
        hasCH = false;
        myClusterCH = electedCH;
        electedCH = electedCH;
        isOrphan = false;
        
        cancelTimer(CH_REELECTION);
        setStateRx();
        chAdvertisementSent = false;
        chTermEnergyCaptured = false;
        chTermStartEnergy = 0.0;

        InitialCentroidPacket *pkt = new InitialCentroidPacket("CH_REELECT", NETWORK_LAYER_PACKET);
        pkt->setInitialCentroidPacketKind(CH_ELECTION_PACKET);
        pkt->setElectedCH(electedCH);
        pkt->setSource(SELF_NETWORK_ADDRESS);
        pkt->setDestination(BROADCAST_NETWORK_ADDRESS);
        pkt->setByteLength(advPacketSize);
        pkt->setCentroidX(centroidX);
        pkt->setCentroidY(centroidY);
        
        toMacLayer(pkt, BROADCAST_MAC_ADDRESS);
        trace() << "📢 OLD CH " << self << " announced NEW CH " << electedCH;
    }
    
    weightedElectionDone = false;
    
    if(!isCurrentCH && !hasCH && !(electedCH == self)) {
        isCurrentCH = false;
        hasCH = false;
        myClusterCH = -1;
        isOrphan = true;
        electedCH = electedCH;
        trace() << " I was previous CH now I will join: "<< electedCH << " as member: "<< self;
    }
    break;
}
case RUN_KMEANS: {
    // 🚫 Skip k-means from iteration 7 onward
    trace() << "🔍 [K-MEANS] Running at IC: " << self;
    lastRoundIC = false;
    unstableself = false;
    isNextIC = false;
    //globalCounter = 0;
    isFinalIC = false;
    isInKMeansPhase = true;
    subkmeansIteration++;
    kmeansIteration = ((subkmeansIteration - 1) / 5) + 1;
    if (isInKMeansPhase) {
        trace() << "K-mean is true now and the current subkmeansIteration is: " << subkmeansIteration;
    }
    if (kmeansIteration > K+1) {
        trace() << "⏭️ Skipping k-means: kmeansIteration " << kmeansIteration << " >= 7";
        return;
    }
    if(isInitialCentroid) {
    trace()<<"isInitialCentroid is true now";
    }
    if(isNewInitialCentroid) {
    trace()<<"isNewInitialCentroid is true now";
    }
    if(globalStabilityReached) {
    trace()<<"globalStabilityReached is true now";
    }
     isICNow = (isInitialCentroid || isNewInitialCentroid);
    if(isICNow) {
    trace()<<"isICNow is true now";
    }
     canActivate = isICNow && !globalStabilityReached;

    if (!canActivate) {
        trace() << "❌ Node " << self << " skipped k-means: not authorized";
        return;
    }

    if (isSink) {
        trace() << "isSink in K-means: already IC for iter=" << subkmeansIteration << " — skipping";
        break;
    }
    
    if (iterationICs.size() <= kmeansIteration) {
        iterationICs.resize(kmeansIteration + 1);
    }
    
    // Ensure sub-iteration array exists
    int currentSubIter = (subkmeansIteration - 1) % 5; // 0-4 index
    if (iterationICs[kmeansIteration].size() <= currentSubIter) {
        iterationICs[kmeansIteration].resize(currentSubIter + 1);
    }
    
    // Add self to current IC set
    iterationICs[kmeansIteration][currentSubIter].insert(self);
    
    trace() << "🎯 SELF-ADD: Node " << self << " added itself to IC set for iteration ";

    // 🎯 SPECIAL HANDLING FOR ITERATION 6 (fallback stability)
    if (kmeansIteration == K+1 && !globalStabilityReached) {
        afterMaxVoteCount++;
        isFinalIC = true;
        trace() << "🏆 Node " << self << " is FINAL IC at iteration 6";

        std::vector<int> curr = {self};
        for (const auto& m : members) {
            curr.push_back(m.id);
        }
        finalMemberList = curr;

        // Send stability vote
        InitialCentroidPacket *vote = new InitialCentroidPacket("STABLE_VOTE", NETWORK_LAYER_PACKET);
        vote->setInitialCentroidPacketKind(STABLE_VOTE_PACKET);
        vote->setByteLength(advPacketSize);
        vote->setAfterMaxVoteCount(afterMaxVoteCount);
        vote->setSource(SELF_NETWORK_ADDRESS);
        vote->setDestination(BROADCAST_NETWORK_ADDRESS);
        vote->setElectedVoteId(self);
        toMacLayer(vote, BROADCAST_MAC_ADDRESS);
        trace() << "🗳️ Node " << self << " sent STABILITY VOTE at iteration 6";
    }
    
    // Collect members (MUST HAPPEN BEFORE CLEARING)
    vector<int> allX = {myX};
    vector<int> allY = {myY};
    vector<int> allIds = {self};

    for (const auto& m : members) {
        allX.push_back(m.x);
        allY.push_back(m.y);
        allIds.push_back(m.id);
    }

    trace() << "📊 [Members] Total nodes in cluster: " << allX.size() << " for iteration " << kmeansIteration;
    trace() << "ID\tX\tY\tRealDist(m)\tRSSI Est(m)";
    trace() << self << "\t" << myX << "\t" << myY << "\t0.0\t\t0.0";
    for (const auto& m : members) {
        trace() << m.id << "\t" << m.x << "\t" << m.y 
                << "\t" << m.euclideanDistance 
                << "\t\t" << m.rssiEstDistance;
    }

    double sumX = 0.0, sumY = 0.0;
    for (double x : allX) sumX += x;
    for (double y : allY) sumY += y;
    double cx = sumX / allX.size();
    double cy = sumY / allY.size();
    trace() << "🎯 [Centroid] (" << cx << ", " << cy << ") for iteration " << kmeansIteration;

    int bestId = self;
    double minDist = 1e9;
    for (size_t i = 0; i < allX.size(); i++) {
        double d = sqrt(pow(allX[i]-cx,2) + pow(allY[i]-cy,2));
        if (d < minDist) {
            minDist = d;
            bestId = allIds[i];
        }
    }

    trace() << "📍 [Election] Node " << bestId << " is closest to centroid";
    if (self == bestId && !members.empty()) {
        unstableself = true;
        bestId = self;
        chX = myX;
        chY = myY;
        trace() << " newIC is self " << bestId << " is at (" << chX << ", " << chY << ")";
    } else {
        for (const auto& m : members) {
            if (m.id == bestId) {
                unstable = true;
                chX = m.x;
                chY = m.y;
                trace() << " newIC from m.id " << bestId << " is at (" << chX << ", " << chY << ")";
                break;
            }
        }
    }

    // 🎯 BROADCAST ELECTION WITH MEMBERS (BEFORE CLEARING)
    if (unstableself || unstable || (members.empty() && subkmeansIteration >= 1)) {
        if (members.empty() && subkmeansIteration >= 1) {
            bestId = self;
            lastroundIC = bestId;
            trace() << " I'm all alone here " << bestId << " - elected myself for iteration " << kmeansIteration;
        } else {
            lastroundIC = false;
        }

        InitialCentroidPacket *adv = new InitialCentroidPacket("ADV", NETWORK_LAYER_PACKET);
        adv->setInitialCentroidPacketKind(FINAL_CH_ELECTION_PACKET);
        adv->setSubIteration(subkmeansIteration);
        adv->setKmeansIteration(kmeansIteration);
        adv->setByteLength(advPacketSize);
        adv->setSource(SELF_NETWORK_ADDRESS);
        adv->setDestination(BROADCAST_NETWORK_ADDRESS);
        adv->setElectedNodeId(bestId);
        
        // ✅ ADD MEMBER INFORMATION TO EXISTING PACKET
        adv->setMemberCount(allIds.size());
        for (size_t i = 0; i < allIds.size() && i < MAX_MEMBERS; i++) {
            adv->setMemberIds(i, allIds[i]);
        }

        toMacLayer(adv, BROADCAST_MAC_ADDRESS);

        if (lastroundIC) {
            isNextIC = true;
            trace() << "📡 IC is inside lastroundIC " << self << " broadcasting election for iteration " << kmeansIteration 
                    << ": Node " << bestId << " is best IC with " << allIds.size() << " members";
        } else if (unstableself || unstable) {
            trace() << "📡 IC " << self << " broadcasting election for iteration " << kmeansIteration 
                    << ": Node " << bestId << " is best IC with " << allIds.size() << " members";
        }
    }

    // ----------- DEBUG: print memberIDs -----------
    std::vector<int> curr = allIds;
    std::sort(curr.begin(), curr.end());

    trace() << "🔍 curr vector (sorted): ";
    for (int id : curr) trace() << "   " << id;

    trace() << "🔍 prevMemberIds (sorted): ";
    for (int id : prevMemberIds) trace() << "   " << id;

    bool membershipChanged = (curr != prevMemberIds);
    trace() << "🔍 membershipChanged = " << (membershipChanged ? "YES" : "NO");

    // 🎯 UPDATE STATE BEFORE STABILITY CHECK
    prevMemberIds = curr;

    // 🎯 FINAL STABILITY HANDLING (MEMBERSHIP-BASED)
    if (kmeansIteration >= 2 && !globalStabilityReached) {
        bool membershipStable = true;
        
        // Build complete IC sets for last two iterations
        std::set<int> prevIterICs;
        std::set<int> currIterICs;
        
        if ((kmeansIteration-1) < iterationICs.size()) {
            for (size_t sub = 0; sub < iterationICs[kmeansIteration-1].size(); sub++) {
                for (int ic : iterationICs[kmeansIteration-1][sub]) {
                    prevIterICs.insert(ic);
                }
            }
        }
        
        if (kmeansIteration < iterationICs.size()) {
            for (size_t sub = 0; sub < iterationICs[kmeansIteration].size(); sub++) {
                for (int ic : iterationICs[kmeansIteration][sub]) {
                    currIterICs.insert(ic);
                }
            }
        }
        
        if (prevIterICs != currIterICs) {
            membershipStable = false;
            trace() << "🔍 MEMBERSHIP CHANGED: Iteration " << (kmeansIteration-1) 
                    << " ICs = {" << setToString(prevIterICs) << "} vs "
                    << "Iteration " << kmeansIteration 
                    << " ICs = {" << setToString(currIterICs) << "}";
        } else {
            trace() << "✅ MEMBERSHIP STABLE: Iteration " << (kmeansIteration-1) 
                    << " and " << kmeansIteration 
                    << " have identical IC sets: {" << setToString(currIterICs) << "}";
        }
        
        if (membershipStable) {
            trace() << "🎯 MEMBERSHIP STABILITY DETECTED: Iterations " 
                    << (kmeansIteration-1) << " and " << kmeansIteration 
                    << " have identical IC membership";
            
            globalStabilityReached = true;
            clustersStable = true;
            
            // ✅ BROADCAST COMPLETE STABLE IC SET
            auto *global = new InitialCentroidPacket("ITER_END", NETWORK_LAYER_PACKET);
            global->setInitialCentroidPacketKind(ITERATION_END_PACKET_FOR_MATCH);
            global->setSource(SELF_NETWORK_ADDRESS);
            global->setDestination(BROADCAST_NETWORK_ADDRESS);
            global->setElectedGlobalId(self);
            
            // Pack all stable ICs into packet
            std::vector<int> stableICsVec(currIterICs.begin(), currIterICs.end());
            global->setStableICCount(stableICsVec.size());
            for (size_t i = 0; i < stableICsVec.size() && i < MAX_STABLE_ICS; i++) {
                global->setStableICIds(i, stableICsVec[i]);
            }
            
            toMacLayer(global, BROADCAST_MAC_ADDRESS);
            
            trace() << "🎉 GLOBAL STABILITY ACHIEVED by MEMBERSHIP at iteration " << kmeansIteration;
            
            // ✅ ONLY THIS NODE: Mark as final if in stable set
            if (currIterICs.find(self) != currIterICs.end()) {
                isFinalIC = true;
                finalMemberList = prevMemberIds; // Use saved members
                trace() << "✅ Node " << self << " marked as FINAL IC with " 
                        << finalMemberList.size() << " members";
                setTimer(PRINT_MEMBERS, 0.2);
            }
        }
    }

    // 🔹 CLEANUP STATE (AFTER ALL OPERATIONS)
    members.clear();
    isInKMeansPhase = false;
    isNewInitialCentroid = false;
    isInitialCentroid = false;
    
    break;
}
case SETUP_TDMA: {
    if (finalClusterMembers.size()!=0){

    tdmaSchedule.clear();

    for (int id : finalClusterMembers) {
        tdmaSchedule.push_back(id);
    }

    clusterLength = tdmaSchedule.size();

    InitialCentroidPacket *tdma =
        new InitialCentroidPacket("TDMA", NETWORK_LAYER_PACKET);

    tdma->setInitialCentroidPacketKind(TDMA_SCHEDULE_PACKET);
    tdma->setSource(SELF_NETWORK_ADDRESS);
    tdma->setDestination(BROADCAST_NETWORK_ADDRESS);
    tdma->setScheduleArraySize(clusterLength);

    int i = 0;
    for (int id : tdmaSchedule)
        tdma->setSchedule(i++, id);

    toMacLayer(tdma, BROADCAST_MAC_ADDRESS);

    trace() << "📅 CH " << self
            << " TDMA slots=" << clusterLength;

    setTimer(START_SLOT, clusterLength*slotLength);
    }
    else setTimer(START_SLOT, slotLength);
    break;
}


		case START_SLOT:{
			if(isCurrentCH && finalClusterMembers.size()==0) setTimer(START_SLOT, slotLength);	
			else setTimer(START_SLOT, clusterLength*slotLength);
			
			if (isCurrentCH) {
				sendAggregate(); 
				processBufferedPacket();
				trace() << "Node " << self << " Sent Pkt Aggr"  << "\n";
				/*trace() << "📡 [CH] " << self
               			 << " aggregating " << bufferAggregate.size()
                		 << " packets";*/
                		 trace() << "🦞️Node" <<self<< " I'm true now";
			}
			if (!isCurrentCH){
			if(electedCH >= 0) {
			
			 int power = maxPower - ((myCH.rssi) - (sensibility));
      			   levelTxPower(power);

     				   trace() << "📡 [MEM] Node " << self
               			 << " send data packet" <<  "Power=  " << power <<"  my electedCH in start_slot =  " << electedCH;
		
    				    processBufferedPacket();

        			setTimer(END_SLOT, slotLength);
        			}
        			else {
        					cancelTimer(START_SLOT);
						cancelTimer(SETUP_TDMA);
        			 setTimer(GO_TO_SLEEP,0.0);
        			}
        			}
			break;
		}



case GO_TO_SLEEP: {
    if (!isCurrentCH && !isSink) {
        setStateSleep();
        trace() << "😴 Node " << self << " sleeping until next TDMA frame and Until Wake_UP and my electedCH is: "<<electedCH;
    }
    break;
}
case END_SLOT: {
    if (!isSink && !isCurrentCH) {
        trace() << "😴 Node " << self << " slot ended, going to sleep";
        setStateSleep();
    }
    break;
}
case IHAVESLOT_CHECK: {
    if (!isSink && !isCurrentCH) {
        trace() << "😴🤐️😇️ !iHaveSlot " << self << "going to sleep";
        setStateSleep();
    }
    break;
}
case END_RX_WINDOW: {
    if (!isCurrentCH) break;

    trace() << "👑 CH " << self 
            << " TDMA frame ended — aggregating DATA";

    //sendAggregate();

    // Optional: sleep or RX depending on your design
    setStateSleep();

    break;
}
case WAKE_UP: {
    if (!isCurrentCH && !isSink) {
        		cancelTimer(SETUP_TDMA);
			cancelTimer(START_SLOT);
        setStateRx();
        trace() << "🙋️ Node " << self << " WAKING UP FOR THE REELECTION AND EVERYTHING";
    }
    break;
}
case CANCEL_SLOTS: {
    if (!isCurrentCH && !isSink) {
        		cancelTimer(SETUP_TDMA);
			cancelTimer(START_SLOT);
			setTimer(GO_TO_SLEEP,0.0);
        trace() << "🙅️ Node " << self << " CANCELING THE SLOTS AND TDMA FOR THE REELECTION AND EVERYTHING";
    }
    break;
}

    }
}


void initialCentroid::sendAggregate()
{
    if(bufferAggregate.size()!=0) 
    {
    
	double bitsLength = bufferAggregate.size() * dataPacketSize * 1000;
		double energyBit = (aggrConsumption / pow(10,9)) * bitsLength;
		powerDrawn(energyBit);
		
    double dx = myX - 35.0;
    double dy = myY - 35.0;
    double distToSink = sqrt(dx*dx + dy*dy);
    if (distToSink < 0.1) distToSink = 0.1;	
        double power;
    if (distToSink <= 10.0) {
        power = -10;   // Index 7 → max reach 5.6m (aggressive but safe for ≤10m)
    } else if (distToSink <= 20.0) {
        power = -7;   // Index 6 → 17.8m
    } else if (distToSink <= 30.0) {
        power = -5;   // Index 5 → 31.6m
    } else if (distToSink <= 40.0) {
        power = -3;    // Index 4 → 44.7m → OPTIMAL for 40m target
    } else if (distToSink <= 50.0) {
        power = -1;    // Index 3 → 56.2m → conservative (covers max 49.5m)
    } else if (distToSink <= 60.0) {
        power = 0;    // Index 2
    } else if (distToSink <= 80.0) {
        power = 0;    // Index 1
    } else {
        power = 0;     // Index 0 → 100m
    }

    setPowerLevel(power);
    	
    trace() << "⚡ CH " << self
            << " aggregated " << bitsLength
            << " packets, energy=" << energyBit << " J";
            
        trace() << "🗯️🤝️🗯️ CH " << self 
            << " | DistToSink=" << distToSink << "m"
            << " | TX Power=" << power << " dBm";
            
// In sendAggregate() - when CH sends to SINK
trace() << "📤 CH " << SELF_NETWORK_ADDRESS 
        << " sending aggregated packet to SINK (" << SINK_NETWORK_ADDRESS << ")"
        << " containing " << bufferAggregate.size() << " packets";     

    InitialCentroidPacket *aggrPacket =
        new InitialCentroidPacket("ClusterHead Aggredated Packet", NETWORK_LAYER_PACKET);
        aggrPacket->setByteLength(dataPacketSize+4);
    aggrPacket->setInitialCentroidPacketKind(DATA_PACKET);
    aggrPacket->setSource(SELF_NETWORK_ADDRESS);
    aggrPacket->setDestination(SINK_NETWORK_ADDRESS);


		ApplicationPacket *newPacket = new ApplicationPacket("App generic packet", APPLICATION_PACKET);
		newPacket->setData(0);
		newPacket->getAppNetInfoExchange().destination = string("0");
		newPacket->getAppNetInfoExchange().source = selfAddress;
		newPacket->getAppNetInfoExchange().timestamp = simTime();
		newPacket->setApplicationID(applicationID.c_str());
		encapsulatePacket(aggrPacket, newPacket);

    //toMacLayer(aggrPacket, BROADCAST_MAC_ADDRESS);

    //trace() << "📡 CH " << self << " sent aggregated packet to sink";
    		bufferPacket(aggrPacket);
		bufferAggregate.clear();
		}
	}

void initialCentroid::processBufferedPacket()
{
    trace() << "=== BUFFER STATUS ===";
    trace() << "tempTXBuffer: " << tempTXBuffer.size() << " packets";
    trace() << "TXBuffer: " << TXBuffer.size() << " packets";
    trace() << "bufferAggregate: " << bufferAggregate.size() << " packets";
    trace() << "=====================";
    
	while (!tempTXBuffer.empty())
	{
		cPacket *pkt = tempTXBuffer.front();	
		InitialCentroidPacket *netPacket = dynamic_cast <InitialCentroidPacket*>(pkt);
		
		trace() << "Processing tempTXBuffer packet, dest before: " 
		        << (netPacket ? netPacket->getDestination() : "NULL");
		
		//CHInfo info = *CHcandidates.begin();
		stringstream buffer;
		buffer <<  electedCH;
		string dst = buffer.str();
		
		trace() << "myCH.chId: " << electedCH << " → dst string: '" << dst << "'";
		
		netPacket->setDestination(dst.c_str());
		trace() << "Setting destination NOW to CH " << electedCH;
		
		bufferPacket(netPacket); 
		tempTXBuffer.pop();
		
		trace() << "🎯 DEBUG: Setting destination to CH " << dst; 
		trace() << "📤 CM " << SELF_NETWORK_ADDRESS << " sending to CH " << dst;
		trace() << "tempTXBuffer remaining: " << tempTXBuffer.size();
	}
	
	trace() << "Sending " << TXBuffer.size() << " packets from TXBuffer";
	
	while (!TXBuffer.empty()) {
		cPacket* pkt = TXBuffer.front();
		InitialCentroidPacket* netPacket = dynamic_cast<InitialCentroidPacket*>(pkt);
		
		if (netPacket) {
			trace() << "TX→MAC: Packet to " << netPacket->getDestination() 
			        << " from " << netPacket->getSource();
		}
		
		toMacLayer(TXBuffer.front(), BROADCAST_MAC_ADDRESS);
		TXBuffer.pop();
		
		trace() << "TXBuffer remaining: " << TXBuffer.size();
	}
	
	trace() << "processBufferedPacket() complete";
}

void initialCentroid::setStateRx() {
    send(createRadioCommand(SET_STATE, RX), "toMacModule");
}

void initialCentroid::setStateSleep() {
    //if (isCurrentCH) return;  // 🔥 CRITICAL FIX
    send(createRadioCommand(SET_STATE, SLEEP), "toMacModule");
}


void initialCentroid::setPowerLevel(double powerLevel) {
    send(createRadioCommand(SET_TX_OUTPUT, powerLevel), "toMacModule");
}

void initialCentroid::levelTxPower(int linkBudget)
{
	vector<int>::iterator constIterator;
	for (constIterator = powers.begin();
		constIterator != powers.end();
	        constIterator++ ) {
		if(*constIterator > (linkBudget))
		{
			setPowerLevel(*constIterator);
			break;
		}
	}
}

void initialCentroid::readXMLparams()
{
	cXMLElement *rootelement = par("powersConfig").xmlValue();
	if (!rootelement) endSimulation();
	cXMLElement* data = rootelement->getFirstChildWithTag("maxPower");
	maxPower = atoi(data->getNodeValue());
	data = rootelement->getFirstChildWithTag("sensibility");
	sensibility = atoi(data->getNodeValue());
	data = rootelement->getFirstChildWithTag("aggrConsumption");
	aggrConsumption = atoi(data->getNodeValue());
	cXMLElementList sources = rootelement->getChildrenByTagName("power");
	for (int s = 0; s < sources.size(); s++)
		powers.push_back(atoi(sources[s]->getNodeValue()));
	if (powers.size() < 1) endSimulation();
	sort(powers.begin(), powers.end());
}

Displaying InitialCentroid.cc.
