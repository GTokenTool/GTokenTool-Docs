---
description: >-
  文章主要介紹了 Solana 合約開發中的錯誤處理，包括使用 Rust 語言開發的相關機制，列舉了多種錯誤型別如 ProgramError
  及其子型別，如自定義錯誤、引數無效等，還闡述了錯誤處理的好處，如明確性、可維護性和最佳化使用者體驗等。
---

# Solana合約的錯誤處理

### 錯誤處理

Solana合約開發中錯誤處理是一個重要的部分，它幫助開發者和使用者理解合約執行過程中發生的問題。Solana使用Rust程式語言開發智慧合約（稱為程式），並提供了一套豐富的錯誤處理機制，其中包括定義和使用錯誤型別。

在合約開發中，我們需要返回ProgramResult型別，其定義為：

```
 use {
     std::{
         result::Result as ResultGeneric,
     },
 };
 
 pub type ProgramResult = ResultGeneric<(), ProgramError>;
```

其實就是一個使用了ProgramError作為Err部分的Result型別列舉。

### 錯誤型別

上面提到的ProgramError的定義為：

```
/// Reasons the program may fail
 #[derive(Clone, Debug, Deserialize, Eq, Error, PartialEq, Serialize)]
 pub enum ProgramError {
    /// Allows on-chain programs to implement program-specific error types and see them returned
    /// by the Solana runtime. A program-specific error may be any type that is represented as
    /// or serialized to a u32 integer.
    #[error("Custom program error: {0:#x}")]
    Custom(u32),
    #[error("The arguments provided to a program instruction were invalid")]
    InvalidArgument,
    #[error("An instruction's data contents was invalid")]
    InvalidInstructionData,
    #[error("An account's data contents was invalid")]
    InvalidAccountData,
    #[error("An account's data was too small")]
    AccountDataTooSmall,
    #[error("An account's balance was too small to complete the instruction")]
    InsufficientFunds,
    #[error("The account did not have the expected program id")]
    IncorrectProgramId,
    #[error("A signature was required but not found")]
    MissingRequiredSignature,
    #[error("An initialize instruction was sent to an account that has already been initialized")]
    AccountAlreadyInitialized,
    #[error("An attempt to operate on an account that hasn't been initialized")]
    UninitializedAccount,
    #[error("The instruction expected additional account keys")]
    NotEnoughAccountKeys,
    #[error("Failed to borrow a reference to account data, already borrowed")]
    AccountBorrowFailed,
    #[error("Length of the seed is too long for address generation")]
    MaxSeedLengthExceeded,
    #[error("Provided seeds do not result in a valid address")]
    InvalidSeeds,
    #[error("IO Error: {0}")]
    BorshIoError(String),
    #[error("An account does not have enough lamports to be rent-exempt")]
    AccountNotRentExempt,
    #[error("Unsupported sysvar")]
    UnsupportedSysvar,
    #[error("Provided owner is not allowed")]
    IllegalOwner,
    #[error("Accounts data allocations exceeded the maximum allowed per transaction")]
    MaxAccountsDataAllocationsExceeded,
    #[error("Account data reallocation was invalid")]
    InvalidRealloc,
    #[error("Instruction trace length exceeded the maximum allowed per transaction")]
    MaxInstructionTraceLengthExceeded,
    #[error("Builtin programs must consume compute units")]
    BuiltinProgramsMustConsumeComputeUnits,
}
```

#### **`Custom(u32)`** ：

自定義錯誤。允許合約開發者定義具體的錯誤碼。當執行時返回錯誤時，這些自定義的錯誤碼可以幫助確定錯誤發生的具體位置或原因。 既然是用u32類區別合約錯誤，自然我們想到了Rust裡面的enum來定義錯誤：

```
#[derive(Clone, Debug, Eq, Error, FromPrimitive, PartialEq)]
 pub enum HelloWorldError {
     #[error("Not owned by HelloWolrd Program")]
     NotOwnedByHelloWrold,
 }

```

但是這是我們自定義的列舉，要如何讓他變成上面的Custom(u32) 呢？因此需要定義轉換函式：

```
impl From<HelloWorldError> for ProgramError {
     fn from(e: HelloWorldError) -> Self {
         ProgramError::Custom(e as u32)
     }
 }
```

直接將列舉的值，轉換成了Custom裡面的錯誤碼。

錯誤碼有了，但是錯誤碼對應的意義是什麼呢？



```
impl PrintProgramError for HelloWorldError {
    fn print<E>(&self)
    where
        E: 'static + std::error::Error + DecodeError<E> + PrintProgramError + FromPrimitive,
    {
        match self {
            HelloWorldError::NotOwnedByHelloWrold => msg!("Error: Greeted account does not have the correct program id!"),
        }
    }
 }
```

這裡通過PrintProgramError trate的實現，來定義其錯誤訊息。

這樣在出錯的時候，返回相應錯誤。

```
if greeting_account.owner != program_id {
         msg!("Greeted account does not have the correct program id");
         return Err(HelloWorldError::NotOwnedByHelloWrold.into());
     }
```

通過into直接轉換。

### **`InvalidArgument`**：

引數無效。當傳遞給合約指令的引數不符合預期時，會返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
) -> ProgramResult {
    msg!("Hello World Rust program entrypoint");
    //碰到引數無效錯誤，返回錯誤
     Err(ProgramError::InvalidArgument)  
} 
```

### **`InvalidInstructionData`**：

指令資料無效。如果指令的資料欄位包含了非法或不可解析的資料，將返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到 指令資料無效，返回錯誤
      Err(ProgramError::InvalidInstructionData)  
 } 
```

### **`InvalidAccountData`**：

賬戶資料無效。賬戶的資料內容不符合合約要求時，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
) -> ProgramResult {
  msg!("Hello World Rust program entrypoint");
  //碰到賬戶資料無效錯誤，返回錯誤
   Err(ProgramError::InvalidAccountData)  
} 
```

1. **`AccountDataTooSmall`**：

賬戶資料過小。賬戶提供的儲存空間不足以儲存所需的資料時，將返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到 賬戶資料過小，返回錯誤
      Err(ProgramError::AccountDataTooSmall)  
 } 
```

1. **`InsufficientFunds`**：

資金不足。賬戶的餘額不足以完成交易時，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到賬戶的餘額不足，返回錯誤
      Err(ProgramError::InsufficientFunds)  
 } 
```

### **`IncorrectProgramId`**：

程式ID不正確。執行交易時，如果賬戶的程式ID與預期的不一致，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到 程式ID不正確，返回錯誤
      Err(ProgramError::IncorrectProgramId)  
 } 
```

### **`MissingRequiredSignature`**：

缺少必要的簽名。如果交易需要的簽名沒有被提供，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到缺少必要的簽名，返回錯誤
      Err(ProgramError::MissingRequiredSignature)  
 } 
```

### **`AccountAlreadyInitialized`**：

賬戶已經初始化。向已初始化的賬戶傳送初始化指令時，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到向已初始化的賬戶傳送初始化指令，返回錯誤
      Err(ProgramError::AccountAlreadyInitialized)  
 } 
```

### **`UninitializedAccount`**：

未初始化的賬戶。嘗試操作一個未被初始化的賬戶時，將返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到 未初始化的賬戶，返回錯誤
      Err(ProgramError::UninitializedAccount)  
 } 
```

### **`NotEnoughAccountKeys`**：

賬戶金鑰不足。指令需要更多的賬戶金鑰，但沒有提供足夠的時，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到賬戶金鑰不足，返回錯誤
      Err(ProgramError::NotEnoughAccountKeys)  
 } 
```

### **`AccountBorrowFailed`**：

賬戶借用失敗。無法借用對賬戶資料的引用時（可能是由於它已經被借用），返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到賬戶借用失敗，返回錯誤
      Err(ProgramError::AccountBorrowFailed)  
 } 
```

### **`MaxSeedLengthExceeded`**：

種子長度超出最大限制。在地址生成時提供的種子長度過長，將返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到種子長度超出最大限制，返回錯誤
      Err(ProgramError::MaxSeedLengthExceeded)  
 } 
```

### **`InvalidSeeds`**：

種子無效。提供的種子未能生成有效地址時，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到 種子無效錯誤，返回錯誤
      Err(ProgramError::InvalidSeeds)  
 } 
```

### **`BorshIoError(String)`** ：

Borsh序列化/反序列化錯誤。在進行Borsh資料編碼或解碼時發生錯誤，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到Borsh序列化/反序列化錯，返回錯誤
      Err(ProgramError::`BorshIoError("string".to_string()))  
 } 
```

### **`AccountNotRentExempt`**：

賬戶不免租金。賬戶的餘額不足以維持其在區塊鏈上儲存的狀態，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到賬戶不免租金，返回錯誤
      Err(ProgramError::AccountNotRentExempt)  
 } 
```

### **`UnsupportedSysvar`**：

不支援的系統變數。嘗試使用不支援的系統變數時，將返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到不支援的系統變數錯誤，返回錯誤
      Err(ProgramError::UnsupportedSysvar)  
 } 
```

### **`IllegalOwner`**：

非法的所有者。嘗試將賬戶的所有權設定為非法的程式ID時，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到非法的所有，返回錯誤
      Err(ProgramError::IllegalOwner)  
 } 
```

### **`MaxAccountsDataAllocationsExceeded`**：

賬戶資料分配超過每筆交易的最大允許量，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到 賬戶資料分配超過每筆交易的最大允許量，返回錯誤
      Err(ProgramError::MaxAccountsDataAllocationsExceeded)  
 } 
```

### **`InvalidRealloc`**：

無效的重新分配。在嘗試對賬戶資料空間進行重新分配時發生錯誤，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到無效的重新分配，返回錯誤
      Err(ProgramError::InvalidRealloc)  
 } 
```

### **`MaxInstructionTraceLengthExceeded`**：

指令追蹤長度超出每筆交易允許的最大值，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到指令追蹤長度超出每筆交易允許的最大值，返回錯誤
      Err(ProgramError::MaxInstructionTraceLengthExceeded)  
 } 
```

### **`BuiltinProgramsMustConsumeComputeUnits`**：

內建程式必須消耗計算單位。如果內建程式未消耗計算單位，返回此錯誤。

```
pub fn process_instruction(  _program_id: &Pubkey, _accounts: &[AccountInfo],_instruction_data: &[u8],  
 ) -> ProgramResult {
     msg!("Hello World Rust program entrypoint");
     //碰到內建程式必須消耗計算單位，返回錯誤
      Err(ProgramError::BuiltinProgramsMustConsumeComputeUnits)  
 } 
```

### 錯誤處理的好處



1. **明確性**：自定義錯誤使錯誤條件更加明確，便於開發者理解程式碼失敗的原因。
2. **可維護性**：集中管理錯誤型別有助於程式碼的維護和更新。
3. **使用者體驗**：為終端使用者提供更具體的錯誤資訊，有助於他們理解發生了什麼，尤其是在需要除錯或解決問題時。

上面的錯誤基本涵蓋了所有寫合約時可能出現的錯誤型別，即使有漏網之魚不匹配的情況，也可以通過欄位定義錯誤建立適合自己合約的錯誤。



如有不明白或者不清楚的地方，請加入官方電報群：[https://t.me/gtokentool](https://t.me/gtokentool)
