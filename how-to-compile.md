## maybe this language is easily implementable

### manually compiled type-less subset (stub)

```
%define begin_data_stack xchg esp, [data_stack]
%define end_data_stack xchg esp, [data_stack]

; stack of parameter
%define begin_param_stack xchg esp, [param_stack]
%define end_param_stack xchg esp, [param_stack]

; stack of position of first arg for spreading_call
%define begin_arg_stack xchg esp, [arg_stack]
%define end_arg_stack xchg esp, [arg_stack]

; spreading_call counter
%define begin_call_stack xchg esp, [call_stack]
%define end_call_stack xchg esp, [call_stack]


%macro arg_push %1
    begin_arg_stack
    push %1
    end_param_stack
%endmacro

%macro arg_pop %1
    begin_arg_stack
    pop %1
    end_arg_stack
%endmacro

%macro param_push %1
    begin_param_stack
    push %1
    end_param_stack
%endmacro

%macro param_pop %1
    begin_param_stack
    pop %1
    end_param_stack
%endmacro

%macro call_push %1
    begin_call_stack
    push %1
    end_call_stack
%endmacro

%macro call_pop %1
    begin_call_stack
    pop %1
    end_call_stack
%endmacro

%macro repulan_call %1
    end_data_stack
    call %1
    begin_data_stack
%endmacro

%macro repulan_add %0
    pop edx
    pop eax
    add eax, edx
    push eax
%endmacro


; \x { x g(x) } =f
f:
    begin_data_stack

    param_pop eax
    param_push eax
    push eax

    push g

    mov eax, esp
    arg_push eax

    param_pop eax
    param_push eax
    push eax

    repulan_call spreading_call

    param_pop eax
    end_data_stack
    ret

; \x { x 1 + } =g
g:
    begin_data_stack

    param_pop eax
    param_push eax
    push eax

    push 1

    repulan_add

    param_pop eax
    end_data_stack
    ret


spreading_call:
    begin_data_stack

    ; call ecx times
    mov ecx, esp
    pop edx
    sub ecx, edx

    cmp edx, esp
    je .L2
.L1:
    pop eax
    param_push eax

    cmp edx, esp
    jne .L1
.L2:

    ; ebx: func
    pop ebx

    or ecx, ecx
    jz .L4
.L3:
    call_push ebx
    call_push ecx
    repulan_call ebx
    call_pop ecx
    call_pop ebx
    dec ecx
    or ecx, ecx
    jnz .L3
.L4:

    end_data_stack
    ret
```
