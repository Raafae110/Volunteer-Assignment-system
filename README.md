#include <stdio.h> 
#include <string.h> 
#include <stdlib.h> 
#define MAXV 50 
#define MAXE 50 
typedef struct { 
char id[32]; 
char name[64]; 
int from;  
int to;   
} Volunteer; 
typedef struct {          
                                                                                                                        
    char id[32]; 
    char name[64]; 
    int start;  
    int end;    
    int idx;    
} Event; 
 
// Checking Overlap  
int overlap(int a_start, int a_end, int b_start, int b_end) { 
    return !(a_end <= b_start || a_start >= b_end); 
}   
void greedy_assign(Volunteer V[], int vcount, Event E[], int ecount, int assign_out[]) { 
    Event *sorted = malloc(sizeof(Event)*ecount); 
    for (int i=0;i<ecount;i++) sorted[i]=E[i]; 
    for (int i=0;i<ecount-1;i++) 
        for (int j=i+1;j<ecount;j++) 
            if (sorted[i].end > sorted[j].end || 
               (sorted[i].end==sorted[j].end && sorted[i].start > sorted[j].start)) { 
                Event tmp=sorted[i]; sorted[i]=sorted[j]; sorted[j]=tmp; 
            } 
 
    for (int i=0;i<ecount;i++) assign_out[i] = -1; 
    int assignedCountPerVolunteer[MAXV] = {0}; 
    int assignedStart[MAXV][MAXE]; 
    int assignedEnd[MAXV][MAXE]; 
 
    for (int ei=0; ei<ecount; ei++) { 
        Event ev = sorted[ei]; 
        int ev_orig_idx = ev.idx; 
        int picked_vol = -1; 
        for (int vi=0; vi<vcount; vi++) { 
            if (!(V[vi].from <= ev.start && V[vi].to >= ev.end)) continue; 
            int conflict = 0; 
            for (int k=0;k<assignedCountPerVolunteer[vi];k++) { 
                if (overlap(assignedStart[vi][k], assignedEnd[vi][k], ev.start, ev.end)) { conflict=1; break; } 
            } 
            if (!conflict) { picked_vol = vi; break; } 
        } 
        if (picked_vol != -1) { 
            assign_out[ev_orig_idx] = picked_vol; 
            int pos = assignedCountPerVolunteer[picked_vol]++; 
            assignedStart[picked_vol][pos] = ev.start; 
            assignedEnd[picked_vol][pos] = ev.end; 
        } 
    } 
                                                                                                                         
    free(sorted); 
} 
 
// Backtracking: search to maximize assigned events. 
int best_assign[MAXE]; 
int cur_assign[MAXE]; 
int best_count; 
 
void backtrack(Event E[], int ecount, Volunteer V[], int vcount, int ei, 
               int assignedCountPerVolunteer[], int assignedStart[][MAXE], int assignedEnd[][MAXE], int curCount) { 
    if (ei == ecount) { 
        if (curCount > best_count) { 
            best_count = curCount; 
            for (int i=0;i<ecount;i++) best_assign[i] = cur_assign[i]; 
        } 
        return; 
    } 
    if (curCount + (ecount - ei) <= best_count) return; 
 
    for (int vi=0; vi<vcount; vi++) { 
        if (!(V[vi].from <= E[ei].start && V[vi].to >= E[ei].end)) continue; 
        int conflict = 0; 
        for (int k=0;k<assignedCountPerVolunteer[vi];k++) 
            if (overlap(assignedStart[vi][k], assignedEnd[vi][k], E[ei].start, E[ei].end)) { conflict=1; break; } 
        if (conflict) continue; 
        // assign 
        int pos = assignedCountPerVolunteer[vi]++; 
        assignedStart[vi][pos] = E[ei].start; 
        assignedEnd[vi][pos] = E[ei].end; 
        cur_assign[ei] = vi; 
        backtrack(E, ecount, V, vcount, ei+1, assignedCountPerVolunteer, assignedStart, assignedEnd, curCount+1); 
        // undo 
        assignedCountPerVolunteer[vi]--; 
        cur_assign[ei] = -1; 
    } 
    cur_assign[ei] = -1; 
    backtrack(E, ecount, V, vcount, ei+1, assignedCountPerVolunteer, assignedStart, assignedEnd, curCount); 
} 
 
void print_solution(const char *title, int assign_map[], Volunteer V[], Event E[], int ecount) { 
    printf("\n%s\n", title); 
    int total = 0; 
    for (int i=0;i<ecount;i++) { 
        if (assign_map[i] != -1) { 
            printf("Event %s (%s, %02d-%02d) -> Volunteer %s (%s, avail %02d-%02d)\n", 
                E[i].id, E[i].name, E[i].start, E[i].end, 
                                                                                                                            
                V[assign_map[i]].id, V[assign_map[i]].name, V[assign_map[i]].from, V[assign_map[i]].to); 
            total++; 
        } else { 
            printf("Event %s (%s, %02d-%02d) -> UNASSIGNED\n", E[i].id, E[i].name, E[i].start, E[i].end); 
        } 
    } 
    printf("Total assigned events: %d\n", total); 
} 
 
int main() { 
    Volunteer V[MAXV]; 
    Event E[MAXE]; 
    int vcount, ecount; 
     
    printf("Enter no. of volunteers : "); 
    scanf("%d", &vcount); 
    for (int i=0;i<vcount;i++) { 
        printf("\nVolunteer %d ID: ", i+1); 
        scanf("%s", V[i].id); 
        printf("Name: "); 
        scanf("%s", V[i].name); 
        printf("Available from (0-23): ");  
        scanf("%d", &V[i].from); 
        printf("Available to (1-24): ");  
        scanf("%d", &V[i].to); 
    } 
 
    printf("\nEnter no. of events: "); 
    if (scanf("%d", &ecount)!=1 || ecount<=0 || ecount>MAXE) { printf("Invalid count.\n"); return 1;} 
    for (int i=0;i<ecount;i++) { 
        printf("\nEvent %d ID: ", i+1);  
        scanf("%s", E[i].id); 
        printf("Name: "); 
        scanf("%s", E[i].name); 
        printf("Start time (0-23): "); 
        scanf("%d", &E[i].start); 
        printf("End time (1-24): "); 
        scanf("%d", &E[i].end); 
        E[i].idx = i; 
    } 
 
    // GREEDY 
    int greedy_map[MAXE]; 
    for (int i=0;i<ecount;i++) greedy_map[i] = -1; 
    greedy_assign(V, vcount, E, ecount, greedy_map); 
 
// BACKTRACK  
for (int i=0;i<ecount;i++) { cur_assign[i] = -1; best_assign[i] = -1; } 
best_count = 0; 
int assignedCountPerVolunteer[MAXV] = {0}; 
int assignedStart[MAXV][MAXE]; 
int assignedEnd[MAXV][MAXE]; 
backtrack(E, ecount, V, vcount, 0, assignedCountPerVolunteer, assignedStart, assignedEnd, 0); 
print_solution("Greedy Assignment:", greedy_map, V, E, ecount);  
print_solution("Backtracking Assignment:", best_assign, V, E, ecount); 
return 0; 
} 
