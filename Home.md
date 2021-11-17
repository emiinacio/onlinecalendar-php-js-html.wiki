## _Calendário de resevas_
<br>
O calendário tem o intuito de auxiliar e faciliar as marcações onlines, e foi inicialmente planejado para Salão de beleza.

### Features

- [x] Criar Calendário
- [x] Criar botão de mês anterior, mês atual e mês passado
- [x] Criar caixa de datas com os horários
- [x] Criar formulário de confirmação da reseva - modal
- [x] Criar timeslot
- [ ] Criar integração com o banco de dados
- [x] Criar calendário semanal
- [ ] Criar área de login do usuário
- [ ] Criar todos serviços 
<br>
<h4 align="center"> 
	🚧 Em construção...  🚧
</h4>
<br>
• No calendário foi adicionado as seguintes funcionalidades:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Botões para para acessar o mês anterior, mês seguinte e o mês atual no calendário. Ao clicar no próximo mês, o calendário do próximo mês será exibido. Se pressionar o botão anterior, o calendário exibirá os meses anteriores e se pressionar mês atual, exibirá o mês atual.
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Botões para as caixas de datas: <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; • Indisponível<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Este será apenas um botão de espaço reservado na cor vermelha que será exibido para a data que passou. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; • Livre<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sendo um botão verde que pode ser clicado, quando houver reserva disponivel para a data. Ao clicar no botão o usuário será redirecionado a outra página, 
onde poderá inserir seus dados para fazer uma reserva para aquele dia.
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - A seguir da escolha da data, o usuário escolherá o horário, e haverá um formulário que levará o nome do usuário, endereço de e-mail e contacto para fazer a reserva. 
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  - Assim que o formulário for enviado, o usuário verá uma mensagem de sucesso e, para esse dia, as reservas serão fechadas para os outros usuários e o botão vermelho já reservado será exibido.
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Foi criado intervalos de tempo para que o usuário possa reservar um determinado horário naquele dia. Os timeslots terão duração de 60 minutos, a partir das 9h até às 18h.
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Então, adicionei o código jquery e vinculei o manipulador de cliques aos botões verdes do timeslot.
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Também foi criado um calendário semanal para acessar utilize o caminho http://localhost/onlinecalendar/src/views/weekly.php