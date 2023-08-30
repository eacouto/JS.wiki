---------------
# Função Copy # 
---------------
  
   If blnApenasPrazo And (Copy(fField('CONPAG').AsString,3,3) = '000') Then
  Begin
    //Se tiver adiantamento no valor do documento o sistema não deve travar a expedição devido ao caixa estar fechado.
    if (fField('VALDOC').AsFloat) <> (fField('VALADT').AsFloat) then
    begin
      pMensagemOk(MSG_SELECAO_SOMENTE_A_PRAZO);
      Result := False;
      Exit;
    end;
  End;

  neste ponto (Copy(fField('CONPAG').AsString,3,3) = '000'

  Primieiro puxa-se a informação  do campo 'CONPAG' do Dataset atraves do fField  e coloca-se na String e Depois executa-se o Copy 
 
  String = 01000
  Resultado = 000 

  Se o Resultado do Copy for igual  a '000' então a Função retorna 'True' 