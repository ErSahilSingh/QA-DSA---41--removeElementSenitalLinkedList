# QA-DSA---41--removeElementSenitalLinkedList

var removeElements = function(head, val) {
    let sentiel= new ListNode()
    sentiel.next=head
    let prev= sentiel
    while(prev && prev.next){
        if(prev.next.val === val){
            prev.next= prev.next.next;
        }else{
            prev= prev.next
        }
    }
    return sentiel.next
    
};
